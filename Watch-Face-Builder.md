On the Vector Watch Platform anyone can create custom watch faces to use on their watch, share with friends, or even publish in the Vector Watch Store for everyone to use.

To create one, you'll have to log-in to the Developer Platform Portal with your Vector Watch account at https://developer.vectorwatch.com/, click the "My Faces" link then "Create New".

Check out this video explaining how the watch face builder works: https://www.youtube.com/watch?v=uHD8Yzl9sZ0&list=PLTd2OaQUnl9fxdqlh82Qlo29e2GviCh7V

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

Assuming that you are designing your own hands, you can export them as image files (PNGs or similar) and use them on your watch face. The watch will know how to rotate them automatically and uses the rotation offset in a similar way as the Line Hands.

It is advised that the watch hands that you design have an odd number of pixels in width, so that they are nicely aligned to the center of the watch.

## Digital Elements / Digital Time

Use this element to display a digital time (e.g. 10:10:35) on the watch.

The time will be displayed in a box (the red dotted box from the watch emulator), and have a specific alignment relative to the box (top-center, bottom-left, and so on).

You can show/hide the red dotted box, and also enable the watch design grid in the emulator to help you align it properly.

## Streams

This is where you can add certain streams to your watch face. There is a list of predefined streams for you to choose from like Steps, Date, Battery and so on.

Assuming you want to build a watch face that has lots of streams, but not make it look too busy, you can leave some of them "Empty" (from the streams selection).

Please remember that end users that will download your watch face will be able to customize the streams on the watch face.

## Gauges

Gauges are sub-dials that you can add to your watch faces. They can be displayed as hands, or as a round progress bar. They can display time-related data (hour, minute, etc), activity goals, battery level and more.

The Angle Limits setting is useful when you want to have a gauge that does not go for 360 degrees.

## Publishing a watch face

When you are done designing your watch face, you can publish it in the Vector Watch Store. Publishing it privately means that only you will be able to see it in the Vector Watch Store on your phone, assuming that you are logged-in with the same Vector Watch account.

You can also share your watch face with someone that owns a watch. When publishing, choose the "share with friends" option. This will generate a link that you can send to anyone or post on social media. When accessing the link, users will be asked to log-in and "accept the watch face". Once accepted, it will show up on their phones in the Vector Watch Store.

If you want the watch face to be publicly available to anyone that owns a watch, you can publish it publicly. This will put it "in review", and our team of curators will review it, give you feedback, and eventually approve it in the store.

## Design Resources

We have prepared a set of design resources that can guide you build amazing watch faces.

You can find it at https://drive.google.com/folderview?id=0B8W4q2dpPHLNSGd1eTE4bkFXeEU&usp=sharing

## Sharing your design resources

Have you designed some nice backgrounds and hands? Feel free to upload them here to be shared with our community:

https://drive.google.com/folderview?id=0By9jwPf_cwQBdmI3bUxPY0ZnMHc&usp=sharing