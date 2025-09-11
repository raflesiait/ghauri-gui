import os
import sys
import shlex
import time
import re
import subprocess
from datetime import datetime

from PySide6.QtCore import Qt, QThread, Signal
from PySide6.QtWidgets import (
    QApplication, QMainWindow, QWidget, QVBoxLayout, QHBoxLayout, QLabel,
    QLineEdit, QPushButton, QPlainTextEdit, QComboBox, QCheckBox, QFileDialog,
    QSplitter, QMessageBox
)

APP_TITLE = "Ghauri GUI ( isriadeputra + raflesiait )"
DEFAULT_WSL_DISTRO = "kali-linux"

# ---------- Utilities ----------

def ensure_dirs():
    os.makedirs("requests", exist_ok=True)
    os.makedirs("logs", exist_ok=True)

def safe_name_from_request(raw: str) -> str:
    """
    Ambil host & path dari baris request untuk nama file yang aman.
    Support request mentah seperti:
    POST /path/abc HTTP/1.1
    Host: example.com
    ...
    """
    host = "host"
    path = "request"
    lines = raw.strip().splitlines()
    # Cari request line
    if lines:
        m = re.match(r"^\s*(GET|POST|PUT|PATCH|DELETE|OPTIONS|HEAD)\s+(\S+)\s+HTTP", lines[0], re.I)
        if m:
            path = m.group(2)
    # Cari Host header
    for line in lines[:20]:
        if line.lower().startswith("host:"):
            host = line.split(":", 1)[1].strip()
            break
    base = f"{host}_{path}".replace("://","_")
    base = re.sub(r"[^a-zA-Z0-9._-]", "_", base)
    ts = datetime.now().strftime("%Y%m%d_%H%M%S")
    return f"{base}_{ts}"

def write_request_file_local(raw: str, basename: str) -> str:
    """
    Simpan raw request ke ./requests/<basename>.txt
    Pakai CRLF agar aman untuk raw HTTP.
    """
    fn = os.path.join("requests", f"{basename}.txt")
    # Pastikan ada newline di akhir
    if not raw.endswith("\n"):
        raw = raw + "\n"
    # Convert LF -> CRLF untuk raw HTTP (server tolerant, tapi lebih aman)
    content = raw.replace("\r\n", "\n").replace("\n", "\r\n")
    with open(fn, "w", encoding="utf-8", newline="") as f:
        f.write(content)
    return fn

def build_ghauri_args_local(req_file: str, param: str, extra: str) -> list:
    base = ["ghauri", "-r", req_file, "--batch"]
    if param.strip():
        base += ["-p", param.strip()]
    if extra.strip():
        base += shlex.split(extra.strip())
    return base

def build_ghauri_cmd_wsl(raw: str, param: str, extra: str, distro: str) -> list:
    """
    Buat perintah `wsl -d <distro> bash -lc "<here-doc>; ghauri ..."`
    Kita tulis request ke /tmp/<name>.txt di WSL via here-doc, lalu jalanin ghauri.
    """
    name = safe_name_from_request(raw)
    wsl_req = f"/tmp/{name}.txt"

    # Pastikan newline akhir; gunakan CRLF -> LF karena di WSL
    body = raw
    if not body.endswith("\n"):
        body += "\n"
    body = body.replace("\r\n", "\n")  # WSL pakai LF

    # Escape EOF block dengan delimiter aman
    here_doc = f"cat > {shlex.quote(wsl_req)} << 'EOF__GGA__'\n{body}EOF__GGA__\n"

    # Build ghauri command
    cmd = f"ghauri -r {shlex.quote(wsl_req)} --batch"
    if param.strip():
        cmd += f" -p {shlex.quote(param.strip())}"
    if extra.strip():
        cmd += " " + extra.strip()

    full = f"{here_doc}{cmd}"
    # Jalankan via bash -lc agar here-doc diproses
    return ["wsl", "-d", distro, "bash", "-lc", full]

# ---------- Worker Thread ----------

class RunnerThread(QThread):
    log = Signal(str)
    done = Signal(int, int)  # (exit_code, mode) mode: 0 local, 1 wsl

    def __init__(self, mode_local: bool, cmd_or_args, log_file_path: str):
        super().__init__()
        self.mode_local = mode_local
        self.cmd_or_args = cmd_or_args
        self.log_file_path = log_file_path

    def run(self):
        try:
            with open(self.log_file_path, "w", encoding="utf-8") as lf:
                # Start process
                proc = subprocess.Popen(
                    self.cmd_or_args,
                    stdout=subprocess.PIPE,
                    stderr=subprocess.STDOUT,
                    text=True,
                    bufsize=1
                )
                for line in proc.stdout:
                    line = line.rstrip("\n")
                    self.log.emit(line)
                    lf.write(line + "\n")
                rc = proc.wait()
            self.done.emit(rc, 0 if self.mode_local else 1)
        except Exception as e:
            self.log.emit(f"[ERROR] {e}")
            self.done.emit(1, 0 if self.mode_local else 1)

# ---------- Main Window ----------

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        ensure_dirs()
        self.setWindowTitle(APP_TITLE)
        self.resize(980, 700)

        # Top inputs
        top = QWidget()
        top_layout = QVBoxLayout(top)
        top_layout.setContentsMargins(8, 8, 8, 8)
        top_layout.setSpacing(8)

        # Mode row
        mode_row = QHBoxLayout()
        mode_row.addWidget(QLabel("Run mode:"))
        self.cmbMode = QComboBox()
        self.cmbMode.addItems(["Local (Windows PATH)", "WSL (kali-linux)"])
        self.cmbMode.setCurrentIndex(0)
        self.cmbMode.currentIndexChanged.connect(self.on_mode_change)
        mode_row.addWidget(self.cmbMode)

        self.distLabel = QLabel("WSL distro:")
        self.txtDistro = QLineEdit(DEFAULT_WSL_DISTRO)
        self.distLabel.setVisible(False)
        self.txtDistro.setVisible(False)
        mode_row.addWidget(self.distLabel)
        mode_row.addWidget(self.txtDistro)

        mode_row.addStretch()
        top_layout.addLayout(mode_row)

        # Param & extra row
        opts_row = QHBoxLayout()
        self.txtParam = QLineEdit()
        self.txtParam.setPlaceholderText("Parameter to test (e.g., shift)")
        self.txtExtra = QLineEdit()
        self.txtExtra.setPlaceholderText("Extra Ghauri args (e.g., --technique=B --level=2 --risk=1)")
        opts_row.addWidget(QLabel("Param:"))
        opts_row.addWidget(self.txtParam, 1)
        opts_row.addWidget(QLabel("Extra:"))
        opts_row.addWidget(self.txtExtra, 3)
        top_layout.addLayout(opts_row)

        # Buttons row
        btn_row = QHBoxLayout()
        self.btnRun = QPushButton("Run")
        self.btnSaveOnly = QPushButton("Save Request to File")
        self.btnClear = QPushButton("Clear")
        btn_row.addWidget(self.btnRun)
        btn_row.addWidget(self.btnSaveOnly)
        btn_row.addWidget(self.btnClear)
        btn_row.addStretch()
        top_layout.addLayout(btn_row)

        # Splitter: request editor (top) & log (bottom)
        self.reqEdit = QPlainTextEdit()
        self.reqEdit.setPlaceholderText(
            "Paste RAW HTTP request here (from Burp: right-click > Copy to file / Save item).\n"
            "Contoh:\n"
            "POST /mutasi/laporan/testing/uang-tunai/get HTTP/1.1\n"
            "Host: example.id\n"
            "Content-Type: application/x-www-form-urlencoded\n"
            "Cookie: PHPSESSID=...\n"
            "\n"
            "start=2025-09-07&stop=2025-09-07&testing=ALL&pelanggan=J&kunci=4\n"
        )

        self.logEdit = QPlainTextEdit()
        self.logEdit.setReadOnly(True)
        self.logEdit.setPlaceholderText("Logs will appear here...")

        splitter = QSplitter(Qt.Vertical)
        splitter.addWidget(self.reqEdit)
        splitter.addWidget(self.logEdit)
        splitter.setSizes([420, 260])

        # Layout main
        central = QWidget()
        central_layout = QVBoxLayout(central)
        central_layout.addWidget(top)
        central_layout.addWidget(splitter)
        self.setCentralWidget(central)

        # Signals
        self.btnRun.clicked.connect(self.on_run)
        self.btnSaveOnly.clicked.connect(self.on_save_only)
        self.btnClear.clicked.connect(self.on_clear)

        self.runner = None

    def on_mode_change(self, idx: int):
        wsl = (idx == 1)
        self.distLabel.setVisible(wsl)
        self.txtDistro.setVisible(wsl)

    def append_log(self, text: str):
        self.logEdit.appendPlainText(text)

    def lock_ui(self, lock: bool):
        self.btnRun.setEnabled(not lock)
        self.btnSaveOnly.setEnabled(not lock)
        self.btnClear.setEnabled(not lock)
        self.reqEdit.setReadOnly(lock)

    def on_clear(self):
        self.logEdit.clear()

    def on_save_only(self):
        raw = self.reqEdit.toPlainText().strip()
        if not raw:
            QMessageBox.warning(self, APP_TITLE, "Raw request kosong.")
            return
        name = safe_name_from_request(raw)
        path = write_request_file_local(raw, name)
        self.append_log(f"[INFO] Saved request to {path}")
        QMessageBox.information(self, APP_TITLE, f"Saved:\n{os.path.abspath(path)}")

    def on_run(self):
        raw = self.reqEdit.toPlainText().strip()
        if not raw:
            QMessageBox.warning(self, APP_TITLE, "Raw request belum diisi.")
            return

        param = self.txtParam.text().strip()
        extra = self.txtExtra.text().strip()

        mode_local = (self.cmbMode.currentIndex() == 0)

        # siapkan log file
        base = safe_name_from_request(raw)
        log_path = os.path.join("logs", f"{base}.log")

        if mode_local:
            # Tulis file request di Windows lalu panggil ghauri -r file
            req_file = write_request_file_local(raw, base)
            args = build_ghauri_args_local(req_file, param, extra)
            self.append_log(f"[RUN] {' '.join(shlex.quote(a) for a in args)}")
            self.start_runner(True, args, log_path)
        else:
            # Mode WSL: push ke /tmp/.. di WSL pakai here-doc lalu ghauri -r <wslfile>
            distro = self.txtDistro.text().strip() or DEFAULT_WSL_DISTRO
            cmd = build_ghauri_cmd_wsl(raw, param, extra, distro)
            # Untuk transparansi, tampilkan perintah WSL (dipersingkat)
            shown = " ".join(shlex.quote(c) if i < 4 else "<bash -lc script>" for i, c in enumerate(cmd))
            self.append_log(f"[RUN][WSL] {shown}")
            self.start_runner(False, cmd, log_path)

    def start_runner(self, mode_local: bool, cmd_or_args, log_path: str):
        self.lock_ui(True)
        self.runner = RunnerThread(mode_local, cmd_or_args, log_path)
        self.runner.log.connect(self.append_log)
        self.runner.done.connect(self.on_done)
        self.runner.start()

    def on_done(self, rc: int, mode: int):
        self.lock_ui(False)
        label = "LOCAL" if mode == 0 else "WSL"
        if rc == 0:
            self.append_log(f"[DONE][{label}] Exit code 0")
        else:
            self.append_log(f"[DONE][{label}] Exit code {rc} (check logs)")



if __name__ == "__main__":
    app = QApplication(sys.argv)
    w = MainWindow()
    w.show()
    sys.exit(app.exec())
