# Removal of annoying popup of signin/signup for viewing any question on Quora website 

1. Click on new redirect.
2. Description is optional but I use quora without annoying popup for understandability of Redirect.
3. Example URL can be any quora URL.
4. Include pattern: https://www.quora.com/*
5. Redirect to: https://www.quora.com/$1?share=1
6. Pattern type: Wildcard
7. Pattern description is also optional.
8. Click on Show advanced options.
9. Exclude pattern: https://quora.com/*share=1
10. Click on Save.