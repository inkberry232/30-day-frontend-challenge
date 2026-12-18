# Day 11: Cascade, inheritance and specificity

## Predictions and observations

1. `h1` sets blue, `.heading` sets green, and `#title` sets red. The heading is red because the ID selector has the highest specificity.
2. Reordering those three rules leaves the heading red. Specificity decides the winner before source order when the scores differ.
3. The two `.heading` rules have equal specificity. The later teal rule wins for the paragraph with only that class. The heading stays red because it also matches `#title`.
4. Adding `style="color: orange;"` to the heading makes it orange. An author rule with `color: purple !important` temporarily overrides that normal inline declaration. Remove both experiments afterward.
5. Body color and font family are inherited by the paragraphs unless another rule sets them. The body border is not inherited.

## DevTools practice

Open `index.html` with Live Server, press F12 and inspect “Who wins?” in the Styles pane. Crossed-out declarations lost the conflict. The Computed pane shows the final color. The screenshot shows the finished page after removing the temporary inline and important declarations.
