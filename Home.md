This Wordpress Plugin can merge GPX Files uploaded to Wordpress' Media Library
into one GPX File. Even lot of files or large ones can be merged.

While merging, the Plugin is able to reduce the size of the resulting GPX file. There are two reducing methods:

1. Smart Reduce
Smart Reduce tries to find obsolete waypoints, e.g. multiple points on a straight (or
near straight) line. You can fine tune smart reduce. Default is 1, recommende values
are 1.0 - 3.0. Smart reduce allows to ommit many waypoints without loosing accuracy.
Smart reduce takes 3 Waypoints and calculates the height (in meters) of the triangle you get when
you draw lines between this waypoints.

2. Linear Reduce
This is simple, it ommits waypoints that are closer then the specified value (in meters).
But this results in loosing accuracy.

I would recommend to disable Linear Reducing, but enable Smart Reducing. You can
display maps with over 50'000 waypoints on modern devices like tablets or smartphones.

You can also display a table with statistics of all mergend GPX Files.