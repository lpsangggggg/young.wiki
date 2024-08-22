import sys
from PySide2.QtUiTools import QUiLoader
from PySide2.QtWidgets import QApplication, QLineEdit, QPushButton, QFileDialog, QMessageBox
from PySide2.QtCore import QFile, QIODevice

def upload_pdf():
    # Mở hộp thoại tệp để chọn tệp PDF
    file_dialog = QFileDialog()
    file_path, _ = file_dialog.getOpenFileName(None, "Chọn tệp PDF", "", "PDF Files (*.pdf)")
    
    if file_path:
        # Hiển thị thông báo xác nhận tệp đã được chọn
        QMessageBox.information(None, "Tệp đã chọn", f"Tệp PDF đã chọn: {file_path}")
        # Thực hiện các xử lý khác với tệp PDF nếu cần
    else:
        QMessageBox.warning(None, "Không có tệp nào được chọn", "Vui lòng chọn một tệp PDF.")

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
    # line_edit1 = window.findChild(QLineEdit, "lineEdit_18")
    # line_edit2 = window.findChild(QLineEdit, "lineEdit_17")
    push_button = window.findChild(QPushButton, "pushButton")

    # Kết nối sự kiện nhấn nút với hàm xử lý
    push_button.clicked.connect(upload_pdf)

    window.show()
    sys.exit(app.exec_())
