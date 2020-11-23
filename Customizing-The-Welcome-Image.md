### Adding/Changing Fonts
1. Find a Font that you like you can Browse [Google Fonts](https://fonts.google.com/?preview.text=&preview.text_type=custom).
2. Take Note the of the Font Name and Style Type![](https://user-images.githubusercontent.com/12632936/100015517-b84b7380-2d9d-11eb-90ac-a1bcfc62c92c.PNG)

3. Download the one you like and grab the Font file `<font-name.ttf>` and copy/move to the './Master-Bot/resources/welcome' folder
4. Open the `index.js` file (same folder as you config.json) in your favorite text editor and search for `Canvas.registerFont`
![](https://user-images.githubusercontent.com/12632936/100016478-162c8b00-2d9f-11eb-97f7-30a54668b2d1.png)
5. Change the file name to `<font-name>.ttf` and the Style Type example `Bold, Italic, Light` 
![](https://user-images.githubusercontent.com/12632936/100017448-85ef4580-2da0-11eb-8d4f-c2ca7c7e4292.png)
6 now let's add this font to our image Search for `ctx.font` and change it to what we in Step 5

 