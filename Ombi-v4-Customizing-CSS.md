# Ombi v4 Customizing CSS

## Hotfix for Inline CSS on Ombi v4

**IMPORTANT Note: Please Read and execute the following instructions**

[Ombi v4 Inline CSS Hotfix](https://github.com/tidusjar/Ombi/wiki/Ombi-v4-Inline-CSS-Hotfix)

## Dark and Light Theme Defaults

### Make Ombi Dark Mode with Red Default:

```
.dark .mat-fab.mat-accent, .dark .mat-flat-button.mat-accent, .dark .mat-mini-fab.mat-accent, .dark .mat-raised-button.mat-accent, .dark .mat-list-item.active-list-item, .dark .mat-checkbox-checked.mat-accent .mat-checkbox-background, .dark .mat-checkbox-indeterminate.mat-accent .mat-checkbox-background, .dark .buttons button[type="button"], .dark .mat-tab-label-active[role="tab"] {

background-color: #a30000 !important;

}
```

### Make Ombi LIGHT MODE with Red Default:

```
.mat-fab.mat-accent, .mat-flat-button.mat-accent, .mat-mini-fab.mat-accent, .mat-raised-button.mat-accent, .mat-list-item.active-list-item, .mat-checkbox-checked.mat-accent .mat-checkbox-background, .mat-checkbox-indeterminate.mat-accent .mat-checkbox-background, .buttons button[type="button"], .mat-tab-label-active[role="tab"] {

background-color: #a30000 !important;

}
```

***

## Custom Colors

**NOTE: change all #a30000 to the hex color you want for all the Colored UI (this is Red)**
**Note: Change #121212 which is currently the color black to whatever you want the background color to be.**
**NOTE: A good online tool is this one [Color Selector Tool](https://www.hexcolortool.com) it has RGB, HEX, and RGBA all on one screen. You can use it to find the color you want to change** 

```
.navbar-default .navbar-brand {

color: #a30000;

}

.nav-tabs>li.active>a, .nav-tabs>li.active>a:focus, .nav-tabs>li.active>a:hover {

background-color: #a30000;

border: 1px solid #a30000;

}

.nav>li>a:focus, .nav>li>a:hover {

background-color: #a30000;

}

.navbar-default .navbar-nav>li>a:focus, .navbar-default .navbar-nav>li>a:hover {

color: #a30000;

background-color: #121212;

}

.pace .pace-progress {

background: #a30000;

position: fixed;

z-index: 2000;

top: 0;

right: 100%;

width: 100%;

height: 5px;

}
```
***

## Remove "Sign in with Ombi" (Only "Sign in with Plex")

**Note: I only wanted users to see "Sign in with Plex" option. This css mod attempts to hide the "Sign in with Ombi" option but does not disable it. A user could inspect the HTML element and "unhide" the ombi login option, but my hope is "out of sight == out of mind".**

```
button.mat-focus-indicator.ng-tns-c126-0.mat-raised-button.mat-button-base.mat-primary {
    display: none;
}
```
***

## Increase "Search Bar" for better mobile viewing
** Note: The current search bar is hard coded to "width: 50%". This solution is not perfect nor elegant, but it works for now.**

```
app-nav-search mat-form-field{
    margin-left: -50%;
    min-width: 200%;
}
```

***

## Hide Movies/TV-Shows/Music from Menu

**Note: Basically your going to hide the ID of whatever tab you want to hide using a css tag.**

### Hide TV-Shows

```
#TVtab {
display: none;
}
```

### Hide Movies

```
#Moviestab {
display: none;
}
```

### Hide Music

```
#Music {
display: none;
}
```

## Contributors

**I will be adding more soon. I will be also uploading a custom Theme that is netflix inspired please watch out for that. I will put in here once done.**

**Please thank all the people posting there custom CSS and the people below. Not all of these are mine and im giving credit when due.**
### Reddit
[sokotaro](https://www.reddit.com/user/sokotaro/)
* Remove Sign In with Ombi
* Increase Searchbar on Mobile

[Rockfist93](https://www.reddit.com/user/Rockfist93/)
* Default Light Theme
* Default Dark Theme

[bigworm50](https://www.reddit.com/user/bigworm50/)
*Custom Colored UI

[zimreapers](https://www.reddit.com/user/zimreapers/)
* Hide Movies,TV-Shows,and Music Tabs

### Github
[Cookie-Monster-Coder](https://github.com/Cookie-Monster-Coder)
* Ombi v4 Inline CSS Hotfix
