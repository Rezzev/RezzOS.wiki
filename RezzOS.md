RezzOS is a lightweight Linux-based distribution that uses BusyBox instead of GNU tools and musl instead of glibc.
The ready-made image comes with X11 and JWM; however, you can download the source code to manually remove unwanted components, 
edit the build script (`build.sh`), and run it yourself. The system includes its own package manager,
 `pkg`, which installs packages from the RezzOS repository, as well as `apk` (not the one from Alpine)—this is the same package manager,
but it installs packages from Alpine Linux repositories.