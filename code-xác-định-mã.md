import re

# Định nghĩa mẫu biểu thức chính quy cho 10 chữ số liên tiếp
pattern = r'\b\d{10}\b'

# Chuỗi văn bản cần tìm kiếm
text = 'My social security number is 1234567890.'

# Tìm kiếm mẫu trong chuỗi văn bản
match = re.search(pattern, text)

# Kiểm tra và in kết quả
if match:
    print('SSN found:', match.group())  # Output: 'SSN found: 1234567890'
else:
    print('No SSN found')
