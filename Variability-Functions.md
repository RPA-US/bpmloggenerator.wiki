# Variability Functions

This page will provide a brief description of each of the variability functions available in the system:

- **random_mouse_position:** Generate a random mouse position. The parameters in order are the down-left position of the screenshot position (2 coordinates), the resolution image (2 coordinates), and the height and width of the UI area.
- **random_id_card:** Generate a random identification number for the Spain ID card.
- **random_word_with_first_letter_capital:** Generate a random entity. Words first letter capital.
- **random_path:** Generate a path with random text dir. The parameters are the dir level and the extension file.
- **random_paragraph:** Generate a random lorem ipsum paragraph.
- **random_sentence:** Generate a random lorem ipsum sentence.
- **random_words:** Generate some random lorem ipsum words.
- **image_name_as_num_img_png:** Generates the name of a non-existent png image.
- **random_appname:** Generate a random app name.
- **lorem_word_as_appname:** Generate a random lorem ipsum text as app name.
- **generate_timestamp:** Generate a random timestamp.
- **mouse_position_range_x:** Generate a random mouse position for 'X' coordinate. The parameters are the down-left position of the screenshot position, the - resolution image for the 'X' axis, and the width of the element.
- **mouse_position_range_y:** Generate a random mouse position for the 'Y' coordinate. The parameters are the down-left position of the screenshot position, the - resolution image for 'Y' axis, and the height of the element.
- **mouse_or_keyboard:** Generate a 0 or 1 in the mouse or keyboard entry of the log.
- **replace_gui_component_by_other:** Replace a gui component by another selected.
- **given_text_in_image:** Inserts in the image the text in the log column with the same name as the GUI component. For example, the text in the 'Text' column is - inserted at the location of the visual component 'Text'. The param is the font configuration.
- **hidden_gui_element:** Hides a GUI element with a color. Needs the hexadecimal color starting with # as input.
- **replace_gui_element_various_places:** Replace a GUI component with another selected in múltiple places. Actually without using.
- **screenshot_name_without_root_path:** Generate a copy of the image renamed for the log and return without a relative path.
- **random_text_in_image:** Insert a random text in a image. The param is a text.
- **random_paragraph_in_image:** Insert a random paragraph in the GUI component coordinates. The parameters are font family, Font size, Font color, Background color, Character delimitation, and Random max number of paragraphs.
- **random_words_in_image:** Insert a random word in the GUI component coordinates. The parameters are Font family, Font size, Font color, Background color, and delimitation Random max number of words.
- **random_sentence_in_image:** Insert a random sentence in the GUI component coordinates. The parameters are Font family, Font size, Font color, Background color, and Character delimitation for a paragraph.
- **image_copy_renamed:** Generate a copy of the image renamed for the log.
- **image_copy_renamed_and_return_path:** Generate a copy of the image renamed for the log and return all relative path.