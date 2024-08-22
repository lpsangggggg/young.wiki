import sys
from PySide2.QtUiTools import QUiLoader
from PySide2.QtWidgets import QApplication, QLineEdit, QPushButton
from PySide2.QtCore import QFile, QIODevice

def set_default_values():
    # Giả sử bạn có các QLineEdit với tên là lineEdit1 và lineEdit2
    line_edit1.setText("Giá trị mặc định 1")
    line_edit2.setText("Giá trị mặc định 2")

if __name__ == "__main__":
    app = QApplication(sys.argv)

    ui_file_name = "demo_ui_1.ui"
    ui_file = QFile(ui_file_name)
    if not ui_file.open(QIODevice.ReadOnly):
        print("Cannot open {}: {}".format(ui_file_name, ui_file.errorString()))
        sys.exit(-1)
    loader = QUiLoader()
    window = loader.load(ui_file)
    ui_file.close()
    if not window:
        print(loader.errorString())
        sys.exit(-1)

    # Truy cập các widget
    line_edit1 = window.findChild(QLineEdit, "lineEdit_18")
    line_edit2 = window.findChild(QLineEdit, "lineEdit_17")
    push_button = window.findChild(QPushButton, "pushButton")

    # Kết nối sự kiện nhấn nút với hàm xử lý
    push_button.clicked.connect(set_default_values)

    window.show()
    sys.exit(app.exec_())
