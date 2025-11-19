Universal .gitignore (Copy + Paste)
# ===== Node & JavaScript =====
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

# Environment variables
.env
.env.*
*.env.local
*.env.development.local
*.env.production.local
*.env.test.local

# Build output
dist/
build/
.out/
.next/
.vercel/

# Logs
logs/
*.log
*.log.*
debug.log

# ===== Python =====
__pycache__/
*.py[cod]
*.pyo
*.pyd
*.pdb
.pytest_cache/
.python-version
.venv/
env/
venv/
pip-wheel-metadata/

# Jupyter
.ipynb_checkpoints
*.ipynb

# ===== OS Files =====
.DS_Store
Thumbs.db

# ===== Editor Files =====
.vscode/
.idea/
*.swp
*.swo

# ===== AI / Model Files =====
*.ckpt
*.safetensors
*.pt
*.pth
dataset/
data/
models/
outputs/
checkpoints/

# ===== Temporary / Backup =====
*.tmp
*.temp
*.bak
*.old
*.orig

# ===== Deployment =====
*.token
*.pem
*.key
*.crt
