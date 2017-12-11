Welcome to the Glowkit wiki!

Glowkit is Glowstone's fork of [Paper](https://github.com/PaperMC/Paper), which is a fork of the Spigot API. Glowkit consists of _patches_ to the API source.

The Glowkit Javadocs are available [here](https://glowstone.net/jd/glowkit/).

## Building Glowkit

To build Glowkit, you will need:
 - Linux, macOS or a shell command line on Windows (such as Git Bash);
 - Maven 3.3.X or newer;
 - Git;
 - Java Development Kit.

Once your all set, open your shell terminal and clone Glowkit.

```
git clone https://github.com/GlowstoneMC/Glowkit.git
```

Go inside of the Glowkit directory in which you cloned the source in, and using your shell terminal, execute the `glowkit` script:

```
./glowkit p
```

This will clone the necessary forks (Paper, Spigot, Bukkit) and will apply Glowkit's patches into the `Glowkit-Patched` directory. Once the patch script is done, you can go inside the `Glowkit-Patched` directory and build Glowkit:

```
mvn package install
```

This will create a Glowkit JAR inside the `target` directory, as well as installing Glowkit in your local Maven repository.