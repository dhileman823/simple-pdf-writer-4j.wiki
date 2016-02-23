Welcome to the simple-pdf-writer-4j wiki!

simple-pdf-writer-4j is a simple java library for creating PDF files from scratch. It is built on top of Apache's PDFBox, and supports tables, making it much easier to position elements using rows and columns.

Ex:

                PdfWriter writer = new PdfWriter();
		
		writer.newText("My Title").setBold(true).setFontSize(14).setAlignment("center");
		writer.breakLine();
		
		Table table = writer.newTable();
		table.setBorderColor(new Color(0,0,0));
		
		table.newColumn().setWidth(100);
		table.newColumn().setWidth(300);
		
		TableRow tr1 = table.newRow();
		tr1.newCell().newText("ID").setBold(true);
		tr1.newCell().newText("Comment").setBold(true);
		
		TableRow tr2 = table.newRow();
		tr2.newCell().newText("ID-1");
		tr2.newCell().newText("This is a comment");
		
		TableRow tr3 = table.newRow();
		tr3.newCell().newText("ID-2");
		tr3.newCell().newText("This is another comment");
		
		writer.save("D:\\test.pdf");
		writer.close();

Output:
![image](http://i.imgur.com/z47lXZw.png)