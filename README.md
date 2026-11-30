# Astroic Adventure

A game made in C++ Raylib. You are a alien which wants to go to his planet and deals with asteroids on his way. If you hit 100 asteroids you win, and if you lose all your lives or get 0 as your score you lose. Use WASD controls or arrow keys

# How to install (Linux)
1. Open the terminal app in your linux distro
2. Run "sudo apt install gcc" if you are in a debian based linux distro, or if you are on arch based one, run "sudo pacman -Sy gcc"
3. Clone the project by typing the command "git clone https://github.com/Lightingbolt2469/Astroic-Adventure.git"
4. Then navigate to the project folder named Astroic-Adventure using the cd command or search it up in your chosen file explorer
5. After that, run the command "g++ main.cpp -o main -Iinclude -Llib -Wl,-rpath,'$ORIGIN/lib' -lraylib -lm -lpthread -ldl -lrt && ./main"
6. Lastly run "./main" in terminal to play the game. Enjoy 😉

NOTE : If you want you can right click on the "main.exe" file and click "Show More Options" and click "Create Shortcut" to create a shortcut icon and drag it in your desktop to play the game by double clicking on the shortcut icon if you want.

CREDITS : [raylib](https://raylib.com) by Ramon Santamaria (@raysan5)
