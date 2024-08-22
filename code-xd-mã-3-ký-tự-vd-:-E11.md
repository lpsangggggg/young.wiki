`import re

# Định nghĩa mẫu biểu thức chính quy
pattern = r'\b[A-Z]\d{2}\b'

# Chuỗi văn bản cần tìm kiếm
text = 'The code is A12 and another code is B34.'

# Tìm kiếm mẫu trong chuỗi văn bản
matches = re.findall(pattern, text)

# Kiểm tra và in kết quả
if matches:
    print('Codes found:', matches)
else:
    print('No codes found')
`