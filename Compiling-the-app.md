# We reccomend you building it yourself.
Install [Python 3.13](https://www.python.org/downloads/release/python-31312/) if you're in windows. If you're using a unix based system (macOS/Linux), just use the latest Python. You need [node.js](https://nodejs.org/en/download) to compile the frontend. Follow these instruction once you're done installing both:
- Clone the GitHub repository.
- `cd` into the cloned repository in your local files.
- Ensure you have pnpm by running `pnpm --version`.
  - If you don't, install it by `npm install -g pnpm`. If you're running Linux, use `sudo npm install -g pnpm`.
- Create a virtual environment by running: `py -3.13 -m venv venv`. If you're using a unix, do `python3 -m venv venv`.
- Install dependencies for backend with python `venv\Scripts\pip -r requirements.txt` or `venv/bin/pip -r requirements.txt` in unix.
- Install dependencies for python with pnpm `cd src/frontend` `pnpm install --frozen-lockfile` `cd ../..`.
- Build the app `venv\Scripts\python run.py compile` or `venv/bin/python run.py compile` in unix.
- Check the directory at `dist/ThisCordRPC`. Open the executable! `ThisCordRPC.exe` or `ThisCordRPC` if unix.

## Commands in order:
### Windows
```powershell
git clone https://github.com/daveberrys/thiscordrpc.git
cd .\thiscordrpc\src\frontend
pnpm install
cd ..\..
py -3.13 -m venv venv
venv\Scripts\pip install -r .\requirements.txt
venv\Scripts\python run.py compile
.\dist\ThisCordRPC\ThisCordRPC.exe
```

### Unix - Linux/macOS
```powershell
git clone https://github.com/daveberrys/thiscordrpc.git
cd thiscordrpc/src/frontend
pnpm install
cd ../..
python -m venv venv
venv/bin/pip install -r ./requirements.txt
venv/bin/python run.py compile
./dist/ThisCordRPC/ThisCordRPC
```