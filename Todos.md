- [ ] Compartimentlisation
- [ ] Dark

### Settings core (Libraries/LibWebView/)
%%Dark mode%%
- [x] interface_theme line73 (/workspaces/Kitti/Libraries/LibWebView/Settings.h)
- [x] website_color_scheme line74 (/workspaces/Kitti/Libraries/LibWebView/Settings.h)
- [x] comment **lines 984–991** (/workspaces/Kitti/Base/res/ladybird/about-pages/settings.html) holds the Appearance System/Light/Dark buttons.
- [x] comment **lines 1035–1053** (/workspaces/Kitti/Base/res/ladybird/about-pages/settings.html) the website color scheme

- [ ] comment show_all_tabs_button line1164 (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)
- [ ] comment show_sidebar_button line1166 (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)
- [ ] comment show_menu_bar line1168 (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)
- [ ] comment show_bookmarks_bar line1173 (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)
- [x] comment interface_theme line1177 (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)
- [x] comment website_color_scheme line1181 (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)


- [x] Add interface_theme AND website_color_scheme LINE1195 (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)
- [x] comment **322–331** (/workspaces/Kitti/Libraries/LibWebView/Settings.cpp)


### Settings page (Base/res/ladybird/about-pages/settings/appearance.js)
- [x] comment - `interfaceTheme` and `websiteColorScheme` lookups Line9–10
- [x] comment - `setSegmentedValue(...)` calls Line49–50
- [x] comment - `interfaceTheme` change handler Line90–93
- [x] comment - `websiteColorScheme` change handler. Line100–103

### Qt menu (UI/Qt/)

- [x] **`ApplicationActions.cpp`**
	- [x] Lines 172–184 : delete the `set_website_color_scheme` lambda, the menu group creation (line 180), the three menu entries (lines 181–183), and the `update_website_color_scheme_actions()` call (line 184).
	- [x] Lines 396–402: delete the `update_website_color_scheme_actions()` function.
	- [x] Line 417: delete the `update_website_color_scheme_actions();` call inside `appearance_changed()`.
- [x] **`ApplicationActions.h`**
	- [x] Line 68: delete the `color_scheme_menu()` getter.
	- [x] Line 83: delete the `update_website_color_scheme_actions()` declaration.
	- [x] Line 119: delete the `RefPtr<Menu> m_color_scheme_menu;` member.
- [x] **`Application.cpp`**
	- [x] **line 3323**: delete `view_menu->addMenu(create_application_menu(*view_menu, application.color_scheme_menu()));`. This removes the submenu from the View menu.

### Tests that need changes
Tests/UI/Qt/TestCrashReportReviewWidget.cpp
- [x] comment lines 125-150 ( tests switching to dark )

Tests/UI/Qt/TestWebCompatReportReview.cpp
- [x] comment lines 256-261 ( switches to Light )



%%Bookmark%%
ShowBookmarksBar
- [x] OnHover line72 (/workspaces/Kitti/Libraries/LibWebView/Settings.h)
- [ ] 