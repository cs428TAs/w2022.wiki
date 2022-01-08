# Ride Tracker
Ride tracker is a web app that allows users to create and view vehicle maintenance records. It is built on Node and Express, and utilizes a PostgreSQL database for the storing and retrieval of maintenance records.

## Getting Started

#### 1. Clone the code repository.

For guidance on cloning code repositories with Git, please refer to this [guide](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository).
<br>
Once the code has been cloned to your computer, enter its directory.
<br>
For example:
<br>
```bash
cd ride-tracker
```

#### 2. Install the required Node modules.

Since ride tracker is built on Node, you will need to install Node (which includes npm by default) in order to test and contribute to the project. If you don't have Node installed, you can download it [here](https://nodejs.org/en/download/).
<br>
Once you have Node (and npm) installed, use the command:
<br>
```bash
npm install
```

A note on dependencies:

If you encounter errors when you attempt to `npm install`, your system may not have come with the following dependencies, which are required:
```
make
python3
python (or perhaps python-is-python3)
gcc
g++
```
Hint: On an apt based linux distribution (Ubuntu, Linux Mint, Pop!_OS, etc.), you can install a package by running `sudo apt install <package name>`.
For example, to install `make`, run `sudo apt install make`. If you're on Windows, MacOS, or a non-apt based linux distribution, your platform will
most likely have a package manager that works in a similar fashion.

#### 3. Start the local development web server.

To start your development web server, use the command:
<br>
```bash
npm run dev
```
Other scripts for the ride tracker project can be found in the `package.json` file in the root directory of the project.
<br>
These scripts are also summoned via the `npm run` command.

#### 4. Connect to the web server

In your web browser, visit the url `localhost:3000`
<br>
You should now see the Ride Tracker UI.
<br>