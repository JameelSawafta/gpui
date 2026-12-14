gpui: `LineLayout::x_for_index` and `LineLayout::closest_index_for_x` place the caret
on the correct edge of right-to-left characters, such as Arabic. The caret was drawn
one character off in right-to-left text, and clicks put it at the wrong index.
