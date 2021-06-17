Let's say you really want to just embedded that image on your markdown from the screenshot you just took, one way to go is, you create an image `/img` folder, you drop everything in there and you reference back. That's ok, but I'm a Developer, why would I create a `var` if I'm dealing with a `const`? No one is gonna use my screenshot... it only makes sense there duh!

Right, if you face yourself on the case above just:

```bash
openssl base64 -in ~/Desktop/Screenshot1234.png | tr -d '\n' | pbcopy
```

Then paste that into your markdown like this:

```md
![inline image](data:image/png;base64,<PASTE HERE!>)
```

 If the image is too big, that can clutter your README making it look like a soup of broccoli, the way I do it is through declared images, like this:

```md
some text
![inline image][embedded_screenshot1234]
hello world

# this sits at the end of your file! 
embedded_screenshot1234:data:image/png;base64,<PASTE HERE!>
```