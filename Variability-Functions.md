# Variability Functions

This page will provide a brief description of each of the variability functions available in the system. 
All functions have an argument list, if the function has no arguments, the argument list must be empty:

## random_mouse_position
This function id is traced with the function *random_mouse_position*.
Generate a random mouse position. The parameters in order are the down-left position of the screenshot position (2 coordinates), the resolution image (2 coordinates), and the height and width of the UI area.
The arguments in order are:
1. Left coordinate.
2. Bot coordinate.
3. Width of the resolution image.
4. Height of the resolution image.
5. Height of the limit position click generation.
6. Width of the limit position click generation.

## random_id_card
This function id is traced with the function *generate_DNI*.
Generate a random identification number for the Spain ID card.

## random_word_with_first_letter_capital
This function id is traced with the function *generate_random_entity*.
Generate a random entity. Words first letter capital.
The arguments in order are:
1. Number of words to generate (optional).

## random_path
This function id is traced with the function *generate_path*.
Generate a path with random text dir. The parameters are the dir level and the extension file.
The arguments in order are:
1. Number of recursive folders to create.
2. Extension of the file to generati (optional).

## random_paragraph
This function id is traced with the function *generate_paragraph*.
Generate a random lorem ipsum paragraph.
The arguments in order are:
1. Number of paragraphs to generate (optional).

## random_sentence
This function id is traced with the function *generate_sentence*.
Generate a random lorem ipsum sentence.

## random_words
This function id is traced with the function *generate_words*.
Generate some random lorem ipsum words.
The arguments in order are:
1. Number of words to generate (optional).

## image_name_as_num_img_png
This function id is traced with the function *generate_screenshot_demo*.
Generates the name of a non-existent png image.
The arguments in order are:
1. Generated path.
2. Number to generate a image name: -number-"_img.png".

## random_appname
This function id is traced with the function *generate_app_demo*.
Generate a random app name.

## lorem_word_as_appname
This function id is traced with the function *generate_lorem_app_demo*.
Generate a random lorem ipsum text as app name.

## generate_timestamp
This function id is traced with the function *generate_timestamp*.
Generate a random timestamp.

## mouse_position_range_x
This function id is traced with the function *generate_mouse_position_x*.
Generate a random mouse position for 'X' coordinate. The parameters are the down-left position of the screenshot position, the - resolution image for the 'X' axis, and the width of the element.
The arguments in order are:
1. Left coordinate.
2. Width of the resolution image.
3. Width of the limit position click generation.

## mouse_position_range_y
This function id is traced with the function *generate_mouse_position_y*.
Generate a random mouse position for the 'Y' coordinate. The parameters are the down-left position of the screenshot position, the - resolution image for 'Y' axis, and the height of the element.
The arguments in order are:
1. Both coordinate.
2. Height of the resolution image.
3. Height of the limit position click generation.

## mouse_or_keyboard
This function id is traced with the function *generate_mousekeyboard*.
Generate a 0 or 1 in the mouse or keyboard entry of the log.

## replace_gui_component_by_other
This function id is traced with the function *replace_gui_element_by_other*.
Replace a gui component by another selected.
The arguments in order are:
1. If is a list of GUI components, select randomly one to be inserted in the screenshot.
2. Destination path for the screenshot edited.
3. Source of the image.
4. Coordinates of the gui element destination position. 
5. If is one GUI component, the selected one  to be inserted in the screenshot.

## given_text_in_image
This function id is traced with the function *insert_text_image*.
Inserts in the image the text in the log column with the same name as the GUI component. For example, the text in the 'Text' column is - inserted at the location of the visual component 'Text'. The param is the font configuration.
The arguments in order are:
1. Text to insert in the image.
2. Font configuration
- Font family. The unique font actually is 'Roboto'.
- A number for the font size.
- Font color in hexadecimal (e.g. "#000000").
- Background color in hexadecimal (e.g. "#000000").
3. Destination path for the screenshot edited.
4. Source of the image.
5. Coordinates of the destination text inside the image.
6. Text to insert in the image in case of want to hidde the background content.

## hidden_gui_element
This function id is traced with the function *hidden_gui_element*.
Hides a GUI element with a color. Needs the hexadecimal color starting with ## as input.
The arguments in order are:
1. Background color in hexadecimal to hidden the element. (p.e. #FFFFF)
2. Destination path for the screenshot edited.
3. Source of the image.
4. Coordinates of the destination colored box.

## screenshot_name_without_root_path
This function id is traced with the function *generate_screenshot_without_root_path*.
Generate a copy of the image renamed for the log and return without a relative path.
Generate a copy of the image renamed for the log. The renamed image is -number-"_img.png"
The arguments in order are:
1. Destination path for the screenshot copy.
2. Number for the new capture filename.

## random_text_in_image
This function id is traced with the function *random_text_image*.
Insert a random text in a image. The param is a text.
1. The basic arguments:
- Font configuration
    - Font family. The unique font actually is 'Roboto'.
    - A number for the font size.
    - Font color in hexadecimal (e.g. "#000000").
    - Background color in hexadecimal (e.g. "#000000").
- Coordinates of the destination text position in the image.
- Destination of the new image.
- Source of the new image.
2. Text to insert.

## random_paragraph_in_image
This function id is traced with the function *random_paragraph_image*.
Insert a random paragraph in the GUI component coordinates. The parameters are font family, Font size, Font color, Background color, Character delimitation, and Random max number of paragraphs.
1. The font configuration:
- Font family. The unique font actually is 'Roboto'.
- A number for the font size.
- Font color in hexadecimal (e.g. "#000000").
- Background color in hexadecimal (e.g. "#000000").
- Delimitation Random max number of words
2. Destination of the new image.
3. Source of the new image.
4. Coordinates of the destination text position in the image.

## random_words_in_image
This function id is traced with the function *random_word_image*.
Insert a random word in the GUI component coordinates. The parameters are: Font family, Font size, Font color, Background color, and delimitation Random max number of words.
1. The font configuration:
- Font family. The unique font actually is 'Roboto'.
-  A number for the font size.
- Font color in hexadecimal (e.g. "#000000").
- Background color in hexadecimal (e.g. "#000000").
- Delimitation Random max number of words
2. Destination of the new image.
3. Source of the new image.
4. Coordinates of the destination text position in the image.
 
## random_sentence_in_image
This function id is traced with the function *random_sentence_image*.
Insert a random sentence in the GUI component coordinates. The parameters are:
1. Font family, Font size, Font color, Background color, and Character delimitation for a paragraph.
2. Source path with filename of the original capture screenshot.
3. Destination path for the screenshot copy.
4. Number for the new capture filename.

## truncated_random_sentence_in_image
This function id is traced with the function *random_sentence_image*.
Insert a random sentence in the GUI component coordinates. The parameters are:
1. Font family, Font size, Font color, Background color, and (in contrast to _random_sentence_in_image_) Character delimitation for the sentence, becasue this function only set one line instead of a paragraph.
2. Source path with filename of the original capture screenshot.
3. Destination path for the screenshot copy.
4. Number for the new capture filename.

## image_copy_renamed
This function id is traced with the function *generate_copied_capture_without_root*.
Generate a copy of the image renamed for the log. The renamed image is -number-"_img.png"
The arguments in order are:
1. Source path with filename of the original capture screenshot.
2. Destination path for the screenshot copy.
3. Number for the new capture filename.

## image_copy_renamed_and_return_path
This function id is traced with the function *generate_copied_capture*.
Generate a copy of the image renamed for the log and return all relative path.
Generate a copy of the image renamed for the log. The renamed image is -number-"_img.png"
The arguments in order are:
1. Source path with filename of the original capture screenshot.
2. Destination path for the screenshot copy.
3. Number for the new capture filename.

## gui_component_status
This function assign an status to an UI element present in the screenshot. Only Leaf UI Elements or Simple UI Elements can have an associated state. Composed UI Elements (forms, dialogs, sheets...) have another information associated like caption, or key-value pairs...
    
States communicate the status of UI elements to the user. Each state should be visually similar and not drastically alter a component, but must have clear affordances that distinguish it from other states and the surrounding layout. States must have clear affordances that distinguish them from one other.

The arguments in order are:
1. The status to be assigned to the UI element
2. Source path with filename of the original capture screenshot.
3. Destination path for the screenshot copy.
4. Number for the new capture filename.

The possible values for an UI element status are:

*     Enabled: An enabled state communicates an interactive component or element.
*     Disabled: A disabled state communicates a noninteractive component or element.
*     Hover: A hover state communicates when a user has placed a cursor above an interactive element.
*     Focused: A focused state communicates when a user has highlighted an element, using an input method such as a keyboard or voice.
*     Selected: A selected state communicates a user choice.
*     Activated: An activated state communicates a highlighted destination, whether initiated by the user or by default.
*     Pressed: A pressed state communicates a user tap.
*     Dragged: A dragged state communicates when a user presses and moves an element.