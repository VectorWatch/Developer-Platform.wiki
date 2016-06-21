On the Vector Watch Platform anyone can create custom watch faces to use on their watch, share with friends, or even publish in the Vector Watch Store for everyone to use.

To create one, you'll have to log-in to the Developer Platform Portal with your Vector Watch account at https://developer.vectorwatch.com/, click the "My Faces" link then "Create New".

A watch face is made of several components:

## The Background Image

A watch face's background image is an optional element that you might add to your watch face. Usually it's the "dial" of your watch face that sits behind all other elements like streams or watch hands.

Designers usually create the background image using tools like Adobe's Photoshop or Gimp, and then upload them when creating the watch face.

One thing that you have to be aware of is the image size. For the Luna, the background image is 240x240 pixels, while on the Meridian it's 144x168 pixels.

Since you might want a pixel to be right in the middle of the watch face, you should leave the last row and column of your background empty. So the design surface is really 239x239 or 143x167, with the center at 119x119 or 71x83.

## The Analog Elements

Assuming you are building a watch face that has analog hands, this is where you add them. There are multiple types of hands that we support. Lines, Disks and Images. Depending on how you want your watch face to look, you can use either one.

### Line Hands

Hands have a certain length, a thickness (you might want to use an odd number of pixels there to be rendered correctly), a rotation point (you can click the "Center" link next to it to make sure it's centered), and a rotation offset.

The rotation offset is an important element since you can use it to give your hands a trail. Try adding an hour, minute and second hands then enter something like "-10" to all three elements to see how this works.

### Disk Hands

Disk hands have a disk radius and the rotation offset that represents the distance between the positioning point (usually the center of the watch) and the center of the disk.

Try adding an hour, minute and second disk hands then play with the radius and the rotation offset to see how it varies.

### Image Hands
