This is the last branch made, and I really enjoyed going over the code changes as this implies the expansion of a toolbar and then ducking to its conventional size. How is this achieved? Here is some pseudo-code.

	<android.support.design.widget.AppBarLayout
		android:layout_width="match_parent"
		android:layout_height="256dp"
		android:fitsSystemWindows="true"
		android:theme="@style/ThemeOverlay.AppCompat.Dark.ActionBar">

		<android.support.design.widget.CollapsingToolbarLayout
			android:id="@+id/collapsingToolbar"
			android:layout_width="match_parent"
			android:layout_height="match_parent"
			android:fitsSystemWindows="true"
			app:contentScrim="?attr/colorPrimary"
			app:expandedTitleMarginStart="48dp"
			app:layout_scrollFlags="scroll|exitUntilCollapsed">


			<android.support.v7.widget.Toolbar
				android:id="@+id/toolbar"
				android:layout_width="match_parent"
				android:layout_height="?attr/actionBarSize"
				android:elevation="7dp"
				app:layout_collapseMode="pin"
				app:popupTheme="@style/ThemeOverlay.AppCompat.Light"/>

		</android.support.design.widget.CollapsingToolbarLayout>

	</android.support.design.widget.AppBarLayout>


Now there is a new CollapsingToolbarLayout in between AppBarLayout and ToolBar. The collapsingToolbarLayout can be a bit taller than the toolbar. Once the user scrolls down, the collapsingToolbarLayout squeezes and goes in height to fit the toolbar. The collapsingToolbarLayout is similar to the relative layout, so in the demo there is an image behind the toolbar which is expanded. I then realized that the collapsingToolbarLayout keeps the background color of the titleBar instead; otherwise, there is a stripe of that color on top of the collapsingToolbarLayout . 

It's a good practice to make the coordinatorLayout, appBarLayout, and collapsingToolbarLayout to have id's. So that when the appBarLayoutis collapsed, then it keeps like that upon rotation. In my case that wasn't working, and then read over that missing id's couldn't keep up with the state.

There is also layout_collapseMode applied to the children of collapsingToolbarLayout. We have the imageView having the parallax, and the toolbar having the pin mode.