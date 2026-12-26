# Web3 Game (Unity WebGL)

> A Unity WebGL game behind a MetaMask wallet login, with a dashboard page.

Visitors connect a MetaMask wallet, see a dashboard with charts and a map, and then start the Unity game in the browser. The wallet is used only to sign in; the page contains no smart contract of its own.

## Files

- `index.html` - wallet login, dashboard and game loader
- `Build/` - Unity WebGL build
- `TemplateData/` - Unity loading-screen files
- `app.js` - minimal MetaMask connection example
- `app.py` - Tkinter window that starts the mining program
- `Miner/` - third-party PhoenixMiner 6.2c for Windows
- `Screenshot/` - screenshots
- `package.json` - web3 and ethers dependencies

## Screenshots

![Screenshot 1](Screenshot/1.png)
![Screenshot 2](Screenshot/2.png)

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/Web3-Game-Unity-Engine.git
cd Web3-Game-Unity-Engine
git lfs pull
```

Large files are stored with [Git LFS](https://git-lfs.com/), so install it first.

You need Node.js and a browser with [MetaMask](https://metamask.io/).
```bash
npm install
npx live-server
```
Connect your wallet on the page that opens, then start the game.

## About the miner

`Miner/` contains a third-party cryptocurrency mining program. **The web game does not need it.** Antivirus software commonly flags such programs, and mining uses a lot of power. Do not run it unless you understand it, trust its source and own the computer.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
