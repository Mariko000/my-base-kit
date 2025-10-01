# ==============================================
# Mac / Linux 用 必須コマンド集
# （Python + Node + Redis + Django 開発環境）
# ==============================================

# 1. 仮想環境作成 & 有効化
python3 -m venv env
source env/bin/activate

# 2. pip を最新にアップグレード
pip install --upgrade pip

# 3. Python パッケージ一括インストール
pip install django==5.1.1 \
djangorestframework \
django-cors-headers \
django-allauth \
django-crispy-forms \
crispy-bootstrap5 \
django-imagekit \
django-webpush \
django-profanity-filter \
pillow \
celery \
redis \
python-dotenv \
black \
isort \
flake8

# 4. Node.js インストール（Homebrew）
brew install node

# 5. Vue プロジェクト依存インストール
cd vue-contents
npm install
npm run dev   # 開発用サーバー起動

# 6. Redis 起動（Celery 用）
brew install redis
brew services start redis

# 7. Django 初期設定
python manage.py migrate
python manage.py createsuperuser  # 必要に応じて
python manage.py runserver


仮想環境アクティベート ：
source env/bin/activate

Vue.js 起動：
npm run dev

サーバー接続：
python manage.py runserver
Starting development server at http://127.0.0.1:8000/
