# Codificador para impressora braille

Windows program that converts Portuguese text to Braille and sends it to a printer through the serial port. It was part of my capstone project in Control and Automation Engineering, in 2023. The screens are in Portuguese.

You type the text or import a `.txt` or `.docx`, pick the COM port and send. The encoded text also shows up on the screen, so it can be tested without a printer.

## Encoding

The text goes to the printer row by row, not letter by letter. Each Braille cell has three rows of two dots, so every line of text becomes three sequences of digits:

```
0  no dots
1  right dot
2  left dot
3  both dots
4  next row
5  new line of text
```

`Ana`, for example, is sent as `512324001041020`:

```
5
1232   first row
4
0010   second row
4
1020   third row
```

There are four cells for three letters because a capital letter needs a sign before it. Numbers need one too, but only before the first digit.

Those signs also count when the text is broken into lines. A line has at most 20 cells, and when the sign and its letter don't fit together at the end, the line stops at 19. Words can be cut in the middle.

Everything is in [Form1.cs](Impressora%20Braille/Form1.cs). Some characters are still missing, like parentheses, brackets, slash and percent. They are listed in a comment there, and the program skips them.

## Running

Open `Impressora Braille.sln` in Visual Studio (.NET Framework 4.7.2).
