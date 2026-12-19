import ctypes
import datetime
import json
import os
import shutil
import subprocess
import tkinter as tk
from tkinter import filedialog, messagebox, simpledialog, ttk
import winreg
import customtkinter as ctk

ctk.set_appearance_mode("dark")
ctk.set_default_color_theme("blue")

APP_TITLE = "Dinh Dong"
CONFIG_FILE = "presets.json"
BACKUP_ROOT = "backups"
DEFAULT_MOUSE_BACKUP = "mouse_backup.reg"

SPI_GETMOUSESPEED = 0x0070
SPI_SETMOUSESPEED = 0x0071

DEFAULT_PRESETS = {
    "Test_A_Balanced": {
        "dpi": 800,
        "sens_x": 1.0,
        "sens_y": 0.9,
        "win_speed": 10,
        "enhance_pointer_precision": False,
        "target_path": "",
        "rating": 4,
        "notes": "Mốc chuẩn để so sánh độ đầm, mượt mà khi ghìm tâm BlueStacks 5"
    },
    "Test_B_LowSense": {
        "dpi": 400,
        "sens_x": 2.0,
        "sens_y": 1.8,
        "win_speed": 10,
        "enhance_pointer_precision": False,
        "target_path": "",
        "rating": 0,
        "notes": "Quy đổi từ Test_A sang 400 DPI."
    }
}

RATING_LABELS = {
    "0": "0",
    "1": "1 ★",
    "2": "2 ★★",
    "3": "3 ★★★",
    "4": "4 ★★★★",
    "5": "5 ★★★★★",
}


def timestamp_now() -> str:
    return datetime.datetime.now().strftime("%Y%m%d_%H%M%S")


def get_windows_pointer_speed() -> int:
    speed = ctypes.c_int(10)
    ok = ctypes.windll.user32.SystemParametersInfoW(SPI_GETMOUSESPEED, 0, ctypes.byref(speed), 0)
    return max(1, min(20, int(speed.value))) if ok else 10


def set_windows_pointer_speed(speed: int):
    speed = max(1, min(20, int(speed)))
    ok = ctypes.windll.user32.SystemParametersInfoW(SPI_SETMOUSESPEED, 0, ctypes.c_void_p(speed), 3)
    if not ok:
        raise OSError("Không thể cập nhật Windows Pointer Speed.")


def load_presets() -> dict:
    if not os.path.exists(CONFIG_FILE):
        save_presets(DEFAULT_PRESETS)
    with open(CONFIG_FILE, "r", encoding="utf-8") as f:
        data = json.load(f)
    for _, p in data.items():
        p.setdefault("dpi", 800)
        p.setdefault("sens_x", 1.0)
        p.setdefault("sens_y", 1.0)
        p.setdefault("win_speed", 10)
        p.setdefault("enhance_pointer_precision", False)
        p.setdefault("target_path", "")
        p.setdefault("rating", 0)
        p.setdefault("notes", "")
    return data


def save_presets(data: dict):
    with open(CONFIG_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=2, ensure_ascii=False)


def backup_mouse_registry(path: str = DEFAULT_MOUSE_BACKUP):
    cmd = ["reg", "export", r"HKCU\Control Panel\Mouse", path, "/y"]
    subprocess.run(cmd, check=True, creationflags=subprocess.CREATE_NO_WINDOW)


def restore_mouse_registry(reg_path: str) -> str:
    if not reg_path or not os.path.exists(reg_path):
        raise FileNotFoundError("File .reg không tồn tại.")
    if not reg_path.lower().endswith(".reg"):
        raise ValueError("Vui lòng chọn đúng file Registry có đuôi .reg.")
    os.makedirs(BACKUP_ROOT, exist_ok=True)
    pre_backup = os.path.join(BACKUP_ROOT, f"mouse_pre_restore_{timestamp_now()}.reg")
    backup_mouse_registry(pre_backup)
    cmd = ["reg", "import", reg_path]
    subprocess.run(cmd, check=True, creationflags=subprocess.CREATE_NO_WINDOW)
    return pre_backup


def apply_mouse_settings(enable_epp: bool, win_speed: int):
    backup_mouse_registry(DEFAULT_MOUSE_BACKUP)
    with winreg.OpenKey(winreg.HKEY_CURRENT_USER, r"Control Panel\Mouse", 0, winreg.KEY_SET_VALUE) as key:
        winreg.SetValueEx(key, "MouseSpeed", 0, winreg.REG_SZ, "1" if enable_epp else "0")
        winreg.SetValueEx(key, "MouseThreshold1", 0, winreg.REG_SZ, "6" if enable_epp else "0")
        winreg.SetValueEx(key, "MouseThreshold2", 0, winreg.REG_SZ, "10" if enable_epp else "0")
    set_windows_pointer_speed(win_speed)


def open_windows_mouse_settings():
    os.startfile("ms-settings:mousetouchpad")


def create_config_backup(target_path: str) -> str:
    if not target_path or not os.path.exists(target_path):
        raise FileNotFoundError("Đường dẫn file hoặc thư mục cấu hình không tồn tại.")
    os.makedirs(BACKUP_ROOT, exist_ok=True)
    base_name = os.path.basename(os.path.normpath(target_path))
    stamp = timestamp_now()
    if os.path.isdir(target_path):
        dest = os.path.join(BACKUP_ROOT, f"{base_name}_{stamp}")
        shutil.copytree(target_path, dest)
        return dest
    dest = os.path.join(BACKUP_ROOT, f"{stamp}_{base_name}")
    shutil.copy2(target_path, dest)
    return dest


def restore_config_backup(backup_source: str, target_path: str):
    if not backup_source or not os.path.exists(backup_source):
        raise FileNotFoundError("File/thư mục backup không tồn tại.")
    if not target_path:
        raise ValueError("Chưa chọn đích khôi phục (file hoặc thư mục cấu hình).")
    if os.path.exists(target_path):
        pre_restore_dir = os.path.join(BACKUP_ROOT, "pre_restore")
        os.makedirs(pre_restore_dir, exist_ok=True)
        base_name = os.path.basename(os.path.normpath(target_path))
        stamp = timestamp_now()
        if os.path.isdir(target_path):
            shutil.copytree(target_path, os.path.join(pre_restore_dir, f"{base_name}_{stamp}"))
            shutil.rmtree(target_path)
            shutil.copytree(backup_source, target_path)
        else:
            shutil.copy2(target_path, os.path.join(pre_restore_dir, f"{stamp}_{base_name}"))
            os.makedirs(os.path.dirname(os.path.abspath(target_path)), exist_ok=True)
            shutil.copy2(backup_source, target_path)
    else:
        if os.path.isdir(backup_source):
            shutil.copytree(backup_source, target_path)
        else:
            os.makedirs(os.path.dirname(os.path.abspath(target_path)), exist_ok=True)
            shutil.copy2(backup_source, target_path)


class DinhDongApp(ctk.CTk):
    def __init__(self):
        super().__init__()
        self.title(APP_TITLE)
        self.geometry("860x600")
        self.minsize(780, 540)
        self.configure(fg_color="#0b111b")

        self.presets = load_presets()
        self.last_backup_path = ""
        self.active_dpi = 800.0

        self._build_background_layers()
        self._build_ui()
        self._load_selected_preset()
        self._refresh_compare_table()

    def _build_background_layers(self):
        # Nền canvas giả lập hình nền xanh neon mờ phía sau các card
        self.bg_canvas = tk.Canvas(self, bg="#0b111b", highlightthickness=0, bd=0)
        self.bg_canvas.place(relx=0, rely=0, relwidth=1, relheight=1)
        self.bg_canvas.bind("<Configure>", self._redraw_bg)

    def _redraw_bg(self, event):
        w, h = max(1, event.width), max(1, event.height)
        c = self.bg_canvas
        c.delete("bg_art")
        c.create_oval(-w * 0.15, -h * 0.25, w * 0.65, h * 0.75, fill="#0c2238", outline="", tags="bg_art")
        c.create_oval(w * 0.45, h * 0.15, w * 1.2, h * 1.2, fill="#091a2c", outline="", tags="bg_art")
        for i in range(0, w, 64):
            c.create_line(i, 0, i, h, fill="#132337", width=1, tags="bg_art")
        for j in range(0, h, 64):
            c.create_line(0, j, w, j, fill="#132337", width=1, tags="bg_art")
        c.create_line(0, h * 0.14, w, h * 0.14, fill="#1d4ed8", width=1, tags="bg_art")

    def _build_ui(self):
        # HEADER
        header = ctk.CTkFrame(self, fg_color="#121a27", corner_radius=12, border_width=1, border_color="#25415e")
        header.pack(fill="x", padx=16, pady=(14, 8))

        ctk.CTkLabel(
            header,
            text="DINH DONG",
            font=ctk.CTkFont(family="Segoe UI", size=22, weight="bold"),
            text_color="#38bdf8",
        ).pack(side="left", padx=18, pady=12)

        ctk.CTkButton(
            header, text="Lưu Preset", width=108, height=34,
            fg_color="#1e293b", hover_color="#334155", border_width=1, border_color="#38526e",
            command=self.on_save,
        ).pack(side="right", padx=(6, 14), pady=12)

        ctk.CTkButton(
            header, text="Áp dụng Chuột", width=128, height=34,
            fg_color="#0ea5e9", hover_color="#0284c7", text_color="#06121f",
            font=ctk.CTkFont(weight="bold"),
            command=self.on_apply_mouse,
        ).pack(side="right", padx=6, pady=12)

        self.edpi_badge = ctk.CTkLabel(
            header, text="eDPI: 800 / 720",
            fg_color="#091523", text_color="#38bdf8",
            corner_radius=16, border_width=1, border_color="#22d3ee",
            font=ctk.CTkFont(size=12, weight="bold"),
            padx=14, pady=6,
        )
        self.edpi_badge.pack(side="right", padx=8, pady=12)

        # PRESET BAR
        quick = ctk.CTkFrame(self, fg_color="#121a27", corner_radius=10, border_width=1, border_color="#223449")
        quick.pack(fill="x", padx=16, pady=(0, 8))

        ctk.CTkLabel(quick, text="Bản test đang chọn:", text_color="#cbd5e1").pack(side="left", padx=(14, 8), pady=10)
        self.preset_var = tk.StringVar(value=list(self.presets.keys())[0])
        self.combo = ctk.CTkOptionMenu(
            quick, variable=self.preset_var, values=list(self.presets.keys()),
            width=220, fg_color="#1a2536", button_color="#273852",
            command=lambda _: self._load_selected_preset(),
        )
        self.combo.pack(side="left", pady=10)

        ctk.CTkButton(quick, text="+ Nhân bản", width=98, fg_color="#1e2b3d", command=self.on_clone_preset).pack(side="left", padx=(10, 4), pady=10)
        ctk.CTkButton(quick, text="Đổi tên", width=78, fg_color="#1e2b3d", command=self.on_rename_preset).pack(side="left", padx=4, pady=10)
        ctk.CTkButton(quick, text="Xóa", width=68, fg_color="#361a29", hover_color="#56253c", command=self.on_delete_preset).pack(side="left", padx=4, pady=10)

        # TABS
        self.tabs = ctk.CTkTabview(
            self, fg_color="#121a27", segmented_button_selected_color="#0284c7",
            segmented_button_unselected_color="#1a2536", corner_radius=12,
            border_width=1, border_color="#223449",
        )
        self.tabs.pack(fill="both", expand=True, padx=16, pady=(0, 8))

        self.tab_sensi = self.tabs.add("Sensi & DPI Lab")
        self.tab_mouse = self.tabs.add("Chuột & Registry")
        self.tab_backup = self.tabs.add("Backup BS5 / Keymap")
        self.tab_compare = self.tabs.add("So sánh A/B")

        self._build_tab_sensi()
        self._build_tab_mouse()
        self._build_tab_backup()
        self._build_tab_compare()

        # STATUS BAR
        self.status_var = tk.StringVar(value="Sẵn sàng. Chuyển tab để tinh chỉnh DPI, Registry hoặc Backup.")
        ctk.CTkLabel(self, textvariable=self.status_var, text_color="#94a3b8", font=ctk.CTkFont(size=12)).pack(
            anchor="w", padx=20, pady=(0, 10)
        )

    def _build_tab_sensi(self):
        self.dpi_var = tk.StringVar(value="800")
        self.x_var = tk.StringVar(value="1.0")
        self.y_var = tk.StringVar(value="0.9")
        self.rating_label_var = tk.StringVar(value="4 ★★★★")
        self.notes_var = tk.StringVar(value="")

        for var in (self.dpi_var, self.x_var, self.y_var):
            var.trace_add("write", lambda *_: self._update_edpi_badge())

        card = ctk.CTkFrame(self.tab_sensi, fg_color="#0e1520", corner_radius=10, border_width=1, border_color="#1e3147")
        card.pack(fill="both", expand=True, padx=6, pady=6)

        # DPI reference
        r0 = ctk.CTkFrame(card, fg_color="transparent")
        r0.pack(fill="x", padx=16, pady=(16, 10))
        ctk.CTkLabel(r0, text="DPI reference:", width=145, anchor="w").pack(side="left")
        ctk.CTkEntry(r0, textvariable=self.dpi_var, width=90).pack(side="left", padx=(0, 10))
        ctk.CTkButton(r0, text="Quy đổi Sensi theo DPI", width=165, fg_color="#1e2d42", command=self.on_convert_by_dpi).pack(side="left")
        self.dpi_slider = ctk.CTkSlider(
            r0, from_=200, to=3200, number_of_steps=30,
            command=lambda v: self.dpi_var.set(str(int(round(v / 100) * 100))),
        )
        self.dpi_slider.pack(side="left", fill="x", expand=True, padx=(14, 0))

        # Sensi X
        r1 = ctk.CTkFrame(card, fg_color="transparent")
        r1.pack(fill="x", padx=16, pady=10)
        ctk.CTkLabel(r1, text="Sensi X (ngang):", width=145, anchor="w").pack(side="left")
        ctk.CTkEntry(r1, textvariable=self.x_var, width=90).pack(side="left", padx=(0, 6))
        ctk.CTkButton(r1, text="−", width=36, fg_color="#1e2d42", command=lambda: self._nudge(self.x_var, -0.05)).pack(side="left", padx=2)
        ctk.CTkButton(r1, text="+", width=36, fg_color="#1e2d42", command=lambda: self._nudge(self.x_var, 0.05)).pack(side="left", padx=2)
        self.x_slider = ctk.CTkSlider(r1, from_=0.1, to=5.0, number_of_steps=98, command=lambda v: self.x_var.set(f"{v:.2f}"))
        self.x_slider.pack(side="left", fill="x", expand=True, padx=(12, 0))

        # Sensi Y
        r2 = ctk.CTkFrame(card, fg_color="transparent")
        r2.pack(fill="x", padx=16, pady=10)
        ctk.CTkLabel(r2, text="Sensi Y (dọc):", width=145, anchor="w").pack(side="left")
        ctk.CTkEntry(r2, textvariable=self.y_var, width=90).pack(side="left", padx=(0, 6))
        ctk.CTkButton(r2, text="−", width=36, fg_color="#1e2d42", command=lambda: self._nudge(self.y_var, -0.05)).pack(side="left", padx=2)
        ctk.CTkButton(r2, text="+", width=36, fg_color="#1e2d42", command=lambda: self._nudge(self.y_var, 0.05)).pack(side="left", padx=2)
        self.y_slider = ctk.CTkSlider(r2, from_=0.1, to=5.0, number_of_steps=98, command=lambda v: self.y_var.set(f"{v:.2f}"))
        self.y_slider.pack(side="left", fill="x", expand=True, padx=(12, 0))

        # Rating
        r3 = ctk.CTkFrame(card, fg_color="transparent")
        r3.pack(fill="x", padx=16, pady=10)
        ctk.CTkLabel(r3, text="Điểm đầm (0-5):", width=145, anchor="w").pack(side="left")
        ctk.CTkOptionMenu(
            r3, variable=self.rating_label_var,
            values=list(RATING_LABELS.values()),
            width=140, fg_color="#1a2536", button_color="#273852",
        ).pack(side="left")

        # Notes
        r4 = ctk.CTkFrame(card, fg_color="transparent")
        r4.pack(fill="x", padx=16, pady=10)
        ctk.CTkLabel(r4, text="Ghi chú test:", width=145, anchor="w").pack(side="left")
        ctk.CTkEntry(r4, textvariable=self.notes_var).pack(side="left", fill="x", expand=True)

    def _build_tab_mouse(self):
        self.speed_var = tk.StringVar(value="10")
        self.epp_var = tk.BooleanVar(value=False)

        f = ctk.CTkFrame(self.tab_mouse, fg_color="#0e1520", corner_radius=10, border_width=1, border_color="#1e3147")
        f.pack(fill="both", expand=True, padx=6, pady=6)

        r1 = ctk.CTkFrame(f, fg_color="transparent")
        r1.pack(fill="x", padx=16, pady=16)
        ctk.CTkLabel(r1, text="Windows Pointer Speed:", width=175, anchor="w").pack(side="left")
        ctk.CTkLabel(r1, textvariable=self.speed_var, width=36, text_color="#38bdf8", font=ctk.CTkFont(weight="bold")).pack(side="left")
        self.speed_slider = ctk.CTkSlider(
            r1, from_=1, to=20, number_of_steps=19,
            command=lambda v: self.speed_var.set(str(int(round(v)))),
        )
        self.speed_slider.pack(side="left", fill="x", expand=True, padx=10)
        ctk.CTkButton(r1, text="Đọc từ Win", width=100, fg_color="#1e2d42", command=self.on_read_win_speed).pack(side="left")

        ctk.CTkCheckBox(
            f, text="Bật Enhance Pointer Precision (thường nên tắt để giữ độ đầm)",
            variable=self.epp_var,
        ).pack(anchor="w", padx=16, pady=8)

        box = ctk.CTkFrame(f, fg_color="#121a27", corner_radius=10, border_width=1, border_color="#223449")
        box.pack(fill="x", padx=16, pady=16)
        ctk.CTkLabel(box, text="Registry Chuột (HKCU\\Control Panel\\Mouse)", text_color="#94a3b8").pack(anchor="w", padx=14, pady=(12, 6))
        btns = ctk.CTkFrame(box, fg_color="transparent")
        btns.pack(fill="x", padx=14, pady=(0, 14))
        ctk.CTkButton(btns, text="Áp dụng & Xuất mouse_backup.reg", fg_color="#0284c7", command=self.on_apply_mouse).pack(side="left", padx=(0, 8))
        ctk.CTkButton(btns, text="Khôi phục từ file .reg", fg_color="#1e2d42", command=self.on_restore_mouse_reg).pack(side="left", padx=4)
        ctk.CTkButton(btns, text="Mở Cài đặt Chuột Win", fg_color="#1e2d42", command=open_windows_mouse_settings).pack(side="right")

    def _build_tab_backup(self):
        self.target_var = tk.StringVar(value="")

        f = ctk.CTkFrame(self.tab_backup, fg_color="#0e1520", corner_radius=10, border_width=1, border_color="#1e3147")
        f.pack(fill="both", expand=True, padx=6, pady=6)

        ctk.CTkLabel(f, text="Đường dẫn file Config hoặc thư mục Keymap BlueStacks 5:").pack(anchor="w", padx=16, pady=(18, 6))
        row = ctk.CTkFrame(f, fg_color="transparent")
        row.pack(fill="x", padx=16, pady=6)
        ctk.CTkEntry(row, textvariable=self.target_var).pack(side="left", fill="x", expand=True, padx=(0, 8))
        ctk.Button(row, text="Chọn File", width=95, fg_color="#1e2d42", command=self.on_pick_file).pack(side="left", padx=3)
        ctk.Button(row, text="Chọn Thư mục", width=115, fg_color="#1e2d42", command=self.on_pick_folder).pack(side="left", padx=3)

        btns = ctk.CTkFrame(f, fg_color="transparent")
        btns.pack(fill="x", padx=16, pady=18)
        ctk.CTkButton(btns, text="Backup ngay", fg_color="#0284c7", command=self.on_backup).pack(side="left", padx=(0, 6))
        ctk.CTkButton(btns, text="Khôi phục bản gần nhất", fg_color="#1e2d42", command=self.on_restore_latest).pack(side="left", padx=6)
        ctk.CTkButton(btns, text="Chọn bản Backup", fg_color="#1e2d42", command=self.on_restore_pick).pack(side="left", padx=6)
        ctk.Button(btns, text="Mở thư mục backups", fg_color="#1e2d42", command=self.on_open_backups).pack(side="right")

    def _build_tab_compare(self):
        style = ttk.Style()
        style.theme_use("clam")
        style.configure("Treeview", background="#0e1520", foreground="#e2e8f0", fieldbackground="#0e1520", rowheight=28, borderwidth=0)
        style.configure("Treeview.Heading", background="#1a2536", foreground="#38bdf8", font=("Segoe UI", 9, "bold"))

        cols = ("name", "dpi", "sens_x", "sens_y", "edpi", "speed", "rating", "notes")
        self.tree = ttk.Treeview(self.tab_compare, columns=cols, show="headings", height=11)
        headers = {"name": "Bản test", "dpi": "DPI", "sens_x": "X", "sens_y": "Y", "edpi": "eDPI X", "speed": "Win", "rating": "Điểm", "notes": "Ghi chú"}
        widths = {"name": 145, "dpi": 60, "sens_x": 55, "sens_y": 55, "edpi": 75, "speed": 50, "rating": 75, "notes": 220}
        for c in cols:
            self.tree.heading(c, text=headers[c])
            self.tree.column(c, width=widths[c], anchor="center" if c != "notes" else "w")
        self.tree.pack(fill="both", expand=True, padx=8, pady=8)
        self.tree.bind("<Double-1>", self._on_tree_double_click)

        bar = ctk.CTkFrame(self.tab_compare, fg_color="transparent")
        bar.pack(fill="x", padx=8, pady=(0, 6))
        ctk.CTkButton(bar, text="Làm mới bảng", width=115, fg_color="#1e2d42", command=self._refresh_compare_table).pack(side="left")
        ctk.CTkLabel(bar, text="Bấm đúp vào hàng để nạp bản test đó.", text_color="#94a3b8").pack(side="right")

    def _nudge(self, var: tk.StringVar, delta: float):
        try:
            val = max(0.05, min(10.0, float(var.get()) + delta))
            var.set(f"{val:.2f}")
            self._sync_sliders()
        except ValueError:
            pass

    def _sync_sliders(self):
        try:
            self.dpi_slider.set(max(200, min(3200, float(self.dpi_var.get()))))
            self.x_slider.set(max(0.1, min(5.0, float(self.x_var.get()))))
            self.y_slider.set(max(0.1, min(5.0, float(self.y_var.get()))))
            self.speed_slider.set(max(1, min(20, int(self.speed_var.get()))))
        except ValueError:
            pass

    def _refresh_compare_table(self):
       
