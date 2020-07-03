To use the font on the PDF page.

- Go to http://www.fpdf.org/makefont and upload the True Type Font in that web site.
- Save the corresponding PHP and compressed Z file in the **~/RepMyBlock/website/pdf/libs/font** directory
- Go to the **~/RepMyBlock/website/pdf/libs/utils/fpdf181/font** directory and Soft Link _(ln -s)_ the PHP and Z file to this directory.