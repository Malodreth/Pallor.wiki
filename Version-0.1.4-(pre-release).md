# Version 0.1.4 
###### Release date: 05/14/2017

* **General**
  
    - Each iteration of the game loop now loads a random pre-generated map
        - Renamed map.txt and added 2 new maps for testing. ***Dev note:** Random selection is disabled
          by default and is only intended for testing in its current form. To unlock, simply set the
          'map_id' variable in main.py to 'pylon.map_select(3)'*
    - Removed pkg_resources module from 'pylon.py' so that it no longer conflicts with various resourcing tools
    - Added 'setup.py' and reorganised the source code to prep for distribution
    - Readded 'pause' to 'Pallor.bat' as its only intended purpose now is for development
    - Built 'main.exe' included with 'prerelease_0.1.4' package
        - Windows users can now enjoy playtesting Pallor without installing Python 3.x or any other dependencies
          by downloading and unzipping 'prerelease_0.1.4'. Double-click 'main.exe' to launch the game