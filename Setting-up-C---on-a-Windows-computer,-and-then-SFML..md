Welcome to the SnakePong wiki!

This is for group members who have yet to have a proper IDE that's not C9 set-up.

1. Install Clion or an IDE of your choice
- You will obtain this for free with your .edu account, it's an amazing IDE and simple.

2. Install MinGWx64 (ver 4.9.2, win32, seh) (if using CLion)
- This had probably the simplest compiler for C++ on windows. Install and specify the compiler's download path into CLion.

3. Install SFML (ver 64, 4.9.2) to C:\ NOT to programfiles, etc
- This will be where our CMake looks for SFML on windows. This will save you a LOT of time.

4. CLion setup
- After the initial setup, go to VCS->Git and setup Git from there.
- Put in the repository's URL and pull from the SFML-BR branch. DO NOT commit or push to master.
- Go to the top-right and edit the configuration, set the working directory to your project directory

This should be sufficient. I will include a basic github tutorial in a bit.