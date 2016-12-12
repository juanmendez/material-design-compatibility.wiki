In order to show or hide the toolbar, while scrolling up and down the content below, we need to wrap each. 
The first one is called the AppBarLayout, and second one can be a NestedScrollView or a RecyclerView.

Having that in place, we configure within xml like this:

    <android.support.design.widget.AppBarLayout
        android:id="@+id/appBarLayout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:fitsSystemWindows="true">

        <android.support.v7.widget.Toolbar app:layout_scrollFlags="scroll|enterAlwaysCollapsed"/>
    </android.support.design.widget.AppBarLayout>

    <!--either use a NestedScrollView or a RecyclerView-->
    <android.support.v4.widget.NestedScrollView
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_behavior="@string/appbar_scrolling_view_behavior">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:orientation="vertical"
            android:paddingTop="10dp"/>

    </android.support.v4.widget.NestedScrollView>


Toolbar does its scroll configuration using layout_scrollFlags, and NestedScrollView using layout_behavior. That last attribute can used in place of a recyclerview. Here are other notes for each of the two attributes.

layout_scrollFlags
* scroll must be always available, and the one of the following options.
* enterAlways, hides on scrolling down, but shows just when starting to scroll up
* enterAlwaysCollapse, does the same except it shows until scrolling up to the very top. 
* exitUntilCollapsed, for this branch demo, this didn't work, but accordingly it keeps the toolbar pinned when content is scrolled down. [See video.](https://goo.gl/7NOaE8)


layout_behavior:
* bottom_sheet_behavior: this one as for my demo is leaving a gap in between the toolbar and linearlayout. 
* appbar_scrolling_view_behavior: this one is simple and is used to sync with the CoordinatorLayout for it to know the content is being scrolled, and so the AppBarLayout must also slide away or come back to the screen.

I noticed the demo showed the AppBarLayout having fitsSystemWindows, and it turns out this property helps this layout to keep a padding and avoid having to hide the system windows. [Here is more about this subject.](https://medium.com/google-developers/why-would-i-want-to-fitssystemwindows-4e26d9ce1eec#.g904zqdwk)

[There is also a good source of information in regards to these features of Material Design.](http://android-developers.blogspot.com/2015/05/android-design-support-library.html)


