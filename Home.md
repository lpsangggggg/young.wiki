Welcome to the young wiki!

# Code cắt 1/2 theo chiều dọc pdf

from PyPDF2 import PdfReader, PdfWriter
from PyPDF2.generic import RectangleObject

def crop_pdf(input_pdf, output_pdf, crop_box):
    pdf_reader = PdfReader(input_pdf)
    pdf_writer = PdfWriter()

    for page_num in range(len(pdf_reader.pages)):
        page = pdf_reader.pages[page_num]
        media_box = page.mediabox

        # Ensure crop_box is within media_box
        crop_box = RectangleObject(crop_box)
        if (crop_box.lower_left[0] < media_box.lower_left[0] or
            crop_box.lower_left[1] < media_box.lower_left[1] or
            crop_box.upper_right[0] > media_box.upper_right[0] or
            crop_box.upper_right[1] > media_box.upper_right[1]):
            raise ValueError(f"CropBox {crop_box} not in MediaBox {media_box} on page {page_num + 1}")

        page.cropbox = crop_box
        pdf_writer.add_page(page)

    with open(output_pdf, 'wb') as out_pdf:
        pdf_writer.write(out_pdf)

# Example usage
input_pdf = "Bill.pdf"
output_pdf = "output1.pdf"
crop_box = [0.0, 0.0, 297.5, 792.0]  # Adjusted height to fit within MediaBox
crop_pdf(input_pdf, output_pdf, crop_box)

