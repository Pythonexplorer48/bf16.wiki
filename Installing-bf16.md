# How to install bf16
## install with pip
in your terminal all you have to do is type this command
```powershell
pip install bf16
```
## install with pip3
its the same as installing with pip just use pip3
```powershell
pip3 install bf16
```
## install with uv pip
install uv
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
install bf16
```powershell
uv pip install bf16 --system
```
## install with .venv
create virtual enviroment
```powershell
python -m venv .venv
```
activate the enviroment
```powershell
.\.venv\Scripts\Activate.ps1
```
install bf16
```powershell
pip install bf16
```
## install with .venv pip3
create virtual enviroment
```powershell
python -m venv .venv
```
activate the enviroment
```powershell
.\.venv\Scripts\Activate.ps1
```
install bf16
```powershell
pip3 install bf16
```
## install with uv venv
install uv
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
create virtual venv
```powershell
uv venv
# or specify version with --python flag example v3.14
uv venv --python 3.14
```
Activate the venv
```powershell
.venv\Scripts\Activate.ps1
install bf16
```powershell
uv pip install bf16 --system
```
that is every way to install bf16 python package