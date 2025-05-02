Hey I'll tell you how to add various info and element on the exported files.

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

1. Navigate to the `SPC_fonts` folder.
2. Add your custom font file (e.g., `MyCustomFont.ttf`) to this folder.
3. Open `Super.Python.Calculator.py`.
4. Locate the following lines:
   ```python
   add_custom_fonts = True
   font_path = "SPC_fonts/Rubik.ttf"
   ```
5. Replace `"SPC_fonts/Rubik.ttf"` with the path to your custom font file. For example:
   ```python
   font_path = "SPC_fonts/MyCustomFont.ttf"
   ```
6. Save the changes and run the program.

The updated font will be applied globally to all graphs the next time you run the program.