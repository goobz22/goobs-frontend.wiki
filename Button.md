Lets start with a review of the button code

I will provide you with the entire output of the code which is acquired here - src/components/Button/index.tsx

https://github.com/goobz22/goobs-repo/blob/production/src/components/Button/index.tsx

Lets keep it simple by looking at these components in context to the interface provided to them in buttons case that is

*   text: string
*   backgroundcolor: string
*   outlinecolor: string
*   fontcolor: string
*   fontlocation: Alignment
*   fontvariant: keyof TypographyPropsVariantOverrides
*   icon: React.ReactNode | false
*   iconcolor: string
*   iconsize: string
*   iconlocation: 'left' | 'top' | 'right'
*   variant: 'text' | 'outlined' | 'contained'
*   onClick: () => void
*   helperfooter: HelperFooterMessage
*   width: string
*   formname: string
*   name: string

I tried to set the naming convention of these props as logically as possible but here is an explanation of each of them either way

* text is used when you need to pass text to the button 
* backgroundcolor is the color passed to button for the background of the contained button variant
* outlinecolor is the color passed to the outline of the button for the outlined button variant
* fontcolor is the color of the font of used for text
* fontlocation controls the alignment of the font within the button and has left, right and center capabilities
* icon allows you to upload an icon to the button for use with or without text
* iconcolor lets you set the color of that icon
* iconsize lets you set the size of that icon
* iconlocation lets you set the location of that icon within the button
* variant has three different options - text, outlined, and contained. text is a button without an outline or background. outlined is an outlined button with no background and contained is a button with a background.
* onClick allows you to pass the functionality for the button in the case of the user clicking the button. also other ways to do this with submit and form submission which will be further detailed in this documentation eventually
* helperfooter works in conjunction with styledcomponent it provides a way to do formvalidation and pass success/error status and messages to the button to make an error appear and you can prevent an onClick from being possible based on the appearance of said error
* width allows you to set the width of the button via percentage or px
* formname and name are used with helperfooter as unique identifiers