## Step 1: Create Template Repo

```bash
mkdir fastapi-app-template
cd fastapi-app-template
git init
```

## Step 2: Install CookieCutter

```bash
sudo apt update
sudo apt install pipx
pipx ensurepath
pipx install cookiecutter
source ~/.bashrc
cookiecutter --version
```

## Step 3: Create Core Template Structure

### Structure
```text
├── README.md
├── cookiecutter.json
└── {{cookiecutter.app_name}}
    ├── dependency.py
    ├── models
    │   └── __init__.py
    ├── repositories
    │   └── __init__.py
    ├── routers
    │   └── __init__.py
    ├── schemas
    │   └── __init__.py
    └── services
        └── __init__.py
```
### Commands for making the Structure

```bash
mkdir -p "{{cookiecutter.app_name}}"/{models,repositories,services,schemas,routers} && touch cookiecutter.json "{{cookiecutter.app_name}}"/{models/__init__.py,repositories/__init__.py,services/__init__.py,schemas/__init__.py,routers/__init__.py,dependency.py
}
```

## Step 4: cookiecutter.json

```bash
{
    "app_name": "app_name"
}
```

## Step 5: Commit and Push

```bash
git add .
git commit  -m "Initial Fastapi app cookiecutter Temmplate"
git remote add origin https://github.com/your-username/fastpi-app-template
git branch -M main
git push origin main
```
## Step 6: Use

```bash
cd project_folder
cookiecutter https://github.com/Sahil-coder50/fastapi-app-template.git --output-dir app/modules
```
