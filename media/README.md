## Research Questions: HTML Images and Accessibility

### Question 1: Why is `<img src="developer.jpg">` incomplete for a meaningful image?

The image element is incomplete because it does not include an `alt` attribute. The `alt` attribute provides alternative text that describes the image to users who rely on screen readers. It also displays when the image cannot load.

### Question 2: Why is `alt="image"` usually poor alternative text?

`alt="image"` is not descriptive. Screen readers already identify the element as an image, so using the word "image" does not communicate what the image contains. Alternative text should describe the image's relevant content or purpose.

### Question 3: What alternative text would you write for your profile image, and why?

I would use: `alt="Portrait of me"`.

This tells users that the image is a portrait of the page owner. A more specific description can be used to describe visible details that help users understand the image.

### Question 4: When should `alt=""` be used?

An empty alt attribute (`alt=""`) should be used for purely decorative images that do not provide meaningful information. This tells screen readers to ignore the image so it does not interrupt the user's experience. It is different from leaving out the `alt` attribute entirely.