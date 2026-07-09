import sys
import socket
import time
from PyQt5.QtWidgets import (QApplication, QMainWindow, QWidget, QVBoxLayout,
                             QHBoxLayout, QLabel, QLineEdit, QPushButton,
                             QTabWidget, QMessageBox, QGroupBox)
from PyQt5.QtCore import Qt, QThread, pyqtSignal, QTimer
from PyQt5.QtGui import QFont

# ===========================
# Класс для управления проектором через TCP (ESC/VP.net)
# ===========================
class EpsonProjector:
    def __init__(self, ip, port=3629, timeout=5):
        self.ip = ip
        self.port = port
        self.timeout = timeout
        self.sock = None

    def _connect(self):
        """Устанавливает TCP-соединение"""
        try:
            self.sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            self.sock.settimeout(self.timeout)
            self.sock.connect((self.ip, self.port))
            return True
        except Exception as e:
            print(f"Ошибка подключения: {e}")
            return False

    def _send_command(self, cmd):
        """Отправляет команду и возвращает ответ"""
        if not self.sock:
            if not self._connect():
                return None
        try:
            full_cmd = cmd + '\r'
            self.sock.send(full_cmd.encode('ascii'))
            time.sleep(0.2)
            response = self.sock.recv(1024).decode('ascii').strip()
            return response
        except Exception as e:
            print(f"Ошибка отправки: {e}")
            self.sock = None
            return None

    def close(self):
        """Закрывает соединение"""
        if self.sock:
            self.sock.close()
            self.sock = None

    def power_on(self):
        return self._send_command("PWR ON")

    def power_off(self):
        return self._send_command("PWR OFF")

    def get_power_status(self):
        resp = self._send_command("PWR?")
        if resp and resp.startswith("PWR="):
            return resp[4:].strip()
        return None

    def shutter_open(self):
        return self._send_command("SHUTTER OPEN")

    def shutter_close(self):
        return self._send_command("SHUTTER CLOSE")

    def get_shutter_status(self):
        resp = self._send_command("SHUTTER?")
        if resp and resp.startswith("SHUTTER="):
            return resp[8:].strip()
        return None


# ===========================
# Поток для фоновых операций
# ===========================
class ProjectorThread(QThread):
    result_signal = pyqtSignal(str, str)

    def __init__(self, projector, command, arg=None):
        super().__init__()
        self.projector = projector
        self.command = command
        self.arg = arg

    def run(self):
        result = None
        cmd_name = self.command
        try:
            if self.command == "power_on":
                result = self.projector.power_on()
                cmd_name = "Включение"
            elif self.command == "power_off":
                result = self.projector.power_off()
                cmd_name = "Выключение"
            elif self.command == "shutter_open":
                result = self.projector.shutter_open()
                cmd_name = "Открытие шторки"
            elif self.command == "shutter_close":
                result = self.projector.shutter_close()
                cmd_name = "Закрытие шторки"
            elif self.command == "get_power":
                status = self.projector.get_power_status()
                result = f"Статус питания: {status}" if status else "Не удалось получить статус"
                cmd_name = "Статус питания"
            elif self.command == "get_shutter":
                status = self.projector.get_shutter_status()
                result = f"Статус шторки: {status}" if status else "Не удалось получить статус"
                cmd_name = "Статус шторки"
            else:
                result = "Неизвестная команда"
        except Exception as e:
            result = f"Ошибка: {str(e)}"
        finally:
            self.projector.close()
        self.result_signal.emit(cmd_name, result)


# ===========================
# Главное окно
# ===========================
class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.projector = None
        self.thread = None
        self.initUI()

    def initUI(self):
        self.setWindowTitle("Управление проектором Epson EB-G7800")
        self.setFixedSize(500, 350)

        central_widget = QWidget()
        self.setCentralWidget(central_widget)
        layout = QVBoxLayout(central_widget)

        tabs = QTabWidget()
        layout.addWidget(tabs)

        # Вкладка 1: Настройка
        tab1 = QWidget()
        tabs.addTab(tab1, "Настройка подключения")
        vbox1 = QVBoxLayout(tab1)
        group = QGroupBox("Параметры проектора")
        vbox1.addWidget(group)
        grid = QVBoxLayout(group)

        ip_layout = QHBoxLayout()
        ip_layout.addWidget(QLabel("IP-адрес:"))
        self.ip_input = QLineEdit("192.168.1.100")
        ip_layout.addWidget(self.ip_input)
        grid.addLayout(ip_layout)

        port_layout = QHBoxLayout()
        port_layout.addWidget(QLabel("Порт:"))
        self.port_input = QLineEdit("3629")
        port_layout.addWidget(self.port_input)
        grid.addLayout(port_layout)

        self.test_btn = QPushButton("Проверить соединение (статус питания)")
        self.test_btn.clicked.connect(self.test_connection)
        grid.addWidget(self.test_btn)

        self.status_label = QLabel("Статус: не подключен")
        self.status_label.setStyleSheet("color: gray;")
        grid.addWidget(self.status_label)
        vbox1.addStretch()

        # Вкладка 2: Питание
        tab2 = QWidget()
        tabs.addTab(tab2, "Питание")
        vbox2 = QVBoxLayout(tab2)
        vbox2.addStretch()

        self.power_on_btn = QPushButton("🟢 Включить проектор")
        self.power_on_btn.setStyleSheet("background-color: #4CAF50; color: white; font-size: 16px; padding: 10px;")
        self.power_on_btn.clicked.connect(lambda: self.execute_command("power_on"))
        vbox2.addWidget(self.power_on_btn)

        self.power_off_btn = QPushButton("🔴 Выключить проектор")
        self.power_off_btn.setStyleSheet("background-color: #f44336; color: white; font-size: 16px; padding: 10px;")
        self.power_off_btn.clicked.connect(lambda: self.execute_command("power_off"))
        vbox2.addWidget(self.power_off_btn)

        self.refresh_power_btn = QPushButton("Обновить статус питания")
        self.refresh_power_btn.clicked.connect(lambda: self.execute_command("get_power"))
        vbox2.addWidget(self.refresh_power_btn)

        self.power_status_label = QLabel("Статус питания: неизвестно")
        self.power_status_label.setAlignment(Qt.AlignCenter)
        self.power_status_label.setStyleSheet("font-weight: bold;")
        vbox2.addWidget(self.power_status_label)
        vbox2.addStretch()

        # Вкладка 3: Шторка
        tab3 = QWidget()
        tabs.addTab(tab3, "Шторка (Shutter)")
        vbox3 = QVBoxLayout(tab3)
        vbox3.addStretch()

        self.shutter_open_btn = QPushButton("📷 Открыть шторку (показать изображение)")
        self.shutter_open_btn.setStyleSheet("background-color: #2196F3; color: white; font-size: 14px; padding: 10px;")
        self.shutter_open_btn.clicked.connect(lambda: self.execute_command("shutter_open"))
        vbox3.addWidget(self.shutter_open_btn)

        self.shutter_close_btn = QPushButton("🚫 Закрыть шторку (скрыть изображение)")
        self.shutter_close_btn.setStyleSheet("background-color: #FF9800; color: white; font-size: 14px; padding: 10px;")
        self.shutter_close_btn.clicked.connect(lambda: self.execute_command("shutter_close"))
        vbox3.addWidget(self.shutter_close_btn)

        self.refresh_shutter_btn = QPushButton("Обновить статус шторки")
        self.refresh_shutter_btn.clicked.connect(lambda: self.execute_command("get_shutter"))
        vbox3.addWidget(self.refresh_shutter_btn)

        self.shutter_status_label = QLabel("Статус шторки: неизвестно")
        self.shutter_status_label.setAlignment(Qt.AlignCenter)
        self.shutter_status_label.setStyleSheet("font-weight: bold;")
        vbox3.addWidget(self.shutter_status_label)
        vbox3.addStretch()

        self.statusBar().showMessage("Готов")

    def get_projector(self):
        ip = self.ip_input.text().strip()
        port = int(self.port_input.text().strip()) if self.port_input.text().strip().isdigit() else 3629
        return EpsonProjector(ip, port)

    def test_connection(self):
        self.status_label.setText("Проверка соединения...")
        self.status_label.setStyleSheet("color: blue;")
        self.execute_command("get_power", is_test=True)

    def execute_command(self, cmd, is_test=False):
        if self.thread and self.thread.isRunning():
            QMessageBox.warning(self, "Занято", "Предыдущая команда еще выполняется")
            return

        projector = self.get_projector()
        self.thread = ProjectorThread(projector, cmd)
        self.thread.result_signal.connect(lambda name, res: self.on_result(name, res, is_test))
        self.thread.start()
        self.statusBar().showMessage(f"Выполняется: {cmd}...")

    def on_result(self, cmd_name, result, is_test=False):
        self.statusBar().showMessage(f"{cmd_name}: {result}")

        if "питания" in result:
            if "ON" in result.upper():
                self.power_status_label.setText("Статус питания: ВКЛЮЧЕН")
                self.power_status_label.setStyleSheet("color: green; font-weight: bold;")
            elif "OFF" in result.upper() or "STANDBY" in result.upper():
                self.power_status_label.setText("Статус питания: ВЫКЛЮЧЕН (ожидание)")
                self.power_status_label.setStyleSheet("color: red; font-weight: bold;")
            else:
                self.power_status_label.setText(result)
                self.power_status_label.setStyleSheet("color: orange; font-weight: bold;")

        if "шторки" in result:
            if "OPEN" in result.upper():
                self.shutter_status_label.setText("Статус шторки: ОТКРЫТА (изображение видно)")
                self.shutter_status_label.setStyleSheet("color: green; font-weight: bold;")
            elif "CLOSE" in result.upper():
                self.shutter_status_label.setText("Статус шторки: ЗАКРЫТА (изображение скрыто)")
                self.shutter_status_label.setStyleSheet("color: red; font-weight: bold;")
            else:
                self.shutter_status_label.setText(result)
                self.shutter_status_label.setStyleSheet("color: orange; font-weight: bold;")

        if is_test:
            if "ON" in result.upper() or "OFF" in result.upper() or "STANDBY" in result.upper():
                self.status_label.setText(f"✅ Соединение установлено. Статус: {result}")
                self.status_label.setStyleSheet("color: green;")
            else:
                self.status_label.setText(f"❌ Не удалось получить статус: {result}")
                self.status_label.setStyleSheet("color: red;")
        else:
            if "power" in cmd_name.lower():
                QTimer.singleShot(1500, lambda: self.execute_command("get_power"))


# ===========================
# Запуск
# ===========================
if __name__ == "__main__":
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec_())
