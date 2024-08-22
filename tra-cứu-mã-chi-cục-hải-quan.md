`# Ví dụ về dictionary`
`data = {`
    `'code1': 'value1',`
    `'code2': 'value2',`
    `'code3': 'value3',`
    `# thêm các cặp mã-giá trị khác`
`}`

`# Truy vấn giá trị dựa trên mã`
`code = 'code1'`
`value = data.get(code, 'default_value')  # 'default_value' là giá trị mặc định nếu mã không tồn tại`
`print(value)`
