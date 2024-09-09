Want a change from purple?

As of v0.1.50 the title bar and all public facing buttons can be changed by editing one file. An option to change the admin buttons may come later.

Within the `assets\css\` folder rename `windmill-custom.css.template` to `windmill-custom.css`

Edit the file to change the text and background colour.

```css
.windmill-title-bar {
    color: #EDE9FE; 
    background-color: #7C3AED; 
}
.windmill-button {
    color: #EDE9FE; 
    background-color: #7C3AED;
    transition: background-color 0.5s; 
}
.btn {
    color: #EDE9FE; 
    background-color: #7C3AED;
    transition: background-color 0.5s; 
}
/* Make this a lighter color */ 
.windmill-button:hover {
    background-color: #6D28D9; 
}
```

Open core/header.tpl , comment out the purple css file and uncomment out the custom one.

From this
```html
<!-- Start of custom colour options -->
  <!-- Ensure only one of the following css files are active  -->
  <!-- Comment out all the others -->  
<link href="themes/{$theme}/assets/css/windmill-purple.css" rel="stylesheet" type="text/css">
  <!-- <link href="themes/{$theme}/assets/css/windmill-dark-red.css" rel="stylesheet" type="text/css"> -->
  <!-- <link href="themes/{$theme}/assets/css/windmill-custom.css" rel="stylesheet" type="text/css"> -->
<!-- End of Custom colours -->
```
to this
```html 
<!-- Start of custom colour options -->
  <!-- Ensure only one of the following css files are active  -->
  <!-- Comment out all the others -->  
  <!-- <link href="themes/{$theme}/assets/css/windmill-purple.css" rel="stylesheet" type="text/css"> -->
  <!-- <link href="themes/{$theme}/assets/css/windmill-dark-red.css" rel="stylesheet" type="text/css"> -->
<link href="themes/{$theme}/assets/css/windmill-custom.css" rel="stylesheet" type="text/css">
<!-- End of Custom colours -->
```