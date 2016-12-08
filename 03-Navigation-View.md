### Slide the Navigation View!

Navigation View is a fragment which slides on top of the view. This has been covered already on another repository made and can be found [here](https://github.com/juanmendez/android-material-design/tree/06_external_navigation_drawer). The difference is the new sliding navigation can scroll horizontally.

A layout called DrawerLayout wraps both a content layout, and a drawer layout. Those are the only two things to keep within in order to make the layout slide. There is no need to write any code for it to work!

This is the [demo](https://goo.gl/AWBNw6) used previously, and it required a sliding fragment where are our new demo uses a NavigationView. One difference is that NavigationView has a header layout on top, and a menu item list just like the one used for an activity or a fragment. [Here is our implemented drawer layout!](https://goo.gl/3no61j)

There is a need for the navigationView to have the status-bar at the very top to be transparent. As it has been shown in repository [Material Styles & Theme](https://github.com/juanmendez/material-style-themes), we need to have a base theme class, and turn it into the parent theme of our main app theme. Having done that we can have values-v21/styles.xml, and add to our app theme the styles we can only cover for api 21 and above. So we add there transparency to our status-bar


    <resources>
        <style name="AppTheme" parent="BaseTheme">
           <item name="android:statusBarColor">@android:color/transparent</item>
        </style>
    </resources>
