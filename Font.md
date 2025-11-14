# Changing t-ui font

t-ui supports `.ttf` and `.otf` font extension.

## Setting a custom font:
1. Move the file into the "t-ui" folder (`config -apply Downloads/font.ttf`)
2. Done!

You don't need to change the file name anymore.


If your font doesn't appear, check if the option `system_font` is true or false (it must be **false**).

## Font sites
- [fontspace.com](http://www.fontspace.com/category/android)
- [fontsquirrel.com](https://www.fontsquirrel.com/fonts/list/popular)

# Setting the font size

Since t-ui 6.4, you can change the font size setting one of the following values:  
- `ram_size`
- `battery_size`
- `device_size`
- `time_size`
- `storage_size`
- `network_size`
- `suggestions_size`
- `input_output_size`

So, the command is (for example):  
`config -set input_output_size 17`