### Getting Started 
>  The welcome image uses Canvas which has a ton of options that you can explore and customize. Some customizations are harder to do than others and this page is here to make it understandable. The options we want to change are inside the `index.js` file that is located in the Master-Bot root folder, which is the same folder that your config.json that you created earlier is in. You can edit `index.js` using your favorite text editor or coding program. The screenshots are from Visual Code Studios but the idea is the same. 

### Changing Background Image
*  **JPEG** (Recommended Format)
easy to change
> 1. Find(or make) an image that you like  
> 2. Rename your Image to `wallpaper.jpg`
> 3. Move/Replace the old wallpaper inside '/Master-Bot/resources/welcome/' folder with your disired image
> 4. Done

### Adding/Changing Fonts
> 1. Find a Font that you like, you can Browse [Google Fonts](https://fonts.google.com/?preview.text=&preview.text_type=custom).
> 2. Take Note of the Font Name and Style Type![](https://user-images.githubusercontent.com/12632936/100015517-b84b7380-2d9d-11eb-90ac-a1bcfc62c92c.PNG)
> 3. Download the one you like and grab the Font file `<font-name.ttf>` and copy/move to the './Master-Bot/resources/welcome' folder
> 4. Open the `index.js` file (same folder as you config.json) in your favorite text editor and search for `Canvas.registerFont`
> ![](https://user-images.githubusercontent.com/12632936/100016478-162c8b00-2d9f-11eb-97f7-30a54668b2d1.png)
> 5. Change the file name to `<font-name>.ttf` and the Style Type example `Bold, Italic, Light` 
> ![](https://user-images.githubusercontent.com/12632936/100017448-85ef4580-2da0-11eb-8d4f-c2ca7c7e4292.png)
> 6. Search for `ctx.font` (there is 2 of them) and edit the font to what you set in the `family: <Name> <style>` in Step 5 
> ![](https://user-images.githubusercontent.com/12632936/100019586-eaf86a80-2da3-11eb-8d30-6394b7238171.png)
> ![](https://user-images.githubusercontent.com/12632936/100019096-20e91f00-2da3-11eb-981d-b1e70f698b23.png)
> 7. Save your work and you are Done


 