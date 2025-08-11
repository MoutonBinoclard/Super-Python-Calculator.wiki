Hey I'll tell you how to add various info and element on the exported files.
NOT USED ANYMORE

## Add a logo
To add a logo, first, create a png file with the logo you want to add. Then you'll need to add it in the "SPC_logo" folder. You can find this folder in the SPC directory.  

Then, open the SPC.py file and locate this line:
```python
logo=True
logo_path = "SPC_logo/pvp_arena_solo.png"
zoom_logo=0.16
```
And change the logo_path to the name of your logo.
You can also change the zoom_logo to make the logo bigger or smaller.  
It should look like this:
```python
logo_path = "SPC_logo/my_logo.png"
```

If you simply don't want a logotype and instead want a title, you can set the logo to False.  
```python
logo=False
```

## Add the name of your tournament
The name of your tournament will only be shown if you set the logo to False.  
To change the name of the tournament, you need to locate this line in the SPC.py file:
```python
tournament_name="Something"
```
and change it to the name of your tournament.  
```python
tournament_name="My tournament"
```

## Display the current date

To display the current date, just put True or False in this line in the SPC.py file.  
```python
date=True
```

## Change the font used

To customize the font used in the graphs:

1. First download any font you want to use and install it on your system. To do so correctly, right-click on the font file and select "Install for all users".
2. Then, open the SPC.py file and locate this line:
```python
add_custom_fonts = True
custom_font = fm.FontProperties(fname=r"C:\Windows\Fonts\FiraCode-VariableFont_wght.ttf")
```
3. Make sure add_custom_fonts is set to True and change the path in custom_font to the path of your font. (The code does not support custom font path. IT MUST BE INSTALLED ON YOUR SYSTEM)
4. If you have an error Font is not found, you can try to delete the file named ```fontlist-vXXX.json``` in the folder ```C:\Users\<your_user>\.matplotlib```. This will force matplotlib to recreate the font cache.