Welcome to the ImageAsciifier wiki!

ImageAsciifier is simple, it works like this:
1. Load in an image
2. Get the pixels of that image into a 3d array
3. Index through the array and stretch the image horizontally to correct for the fact that characters are taller than they are wide
4. Average the values of all the pixels in a character-shaped rectangle
5. Turn that averaged RGB into a single greyscale value
6. Map the greyscale value to a character in an array of characters from darkest to lightest
7. Spit out that character