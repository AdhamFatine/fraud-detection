# Utiliser l'image Python légère
FROM python:3.11-slim

# Définir le répertoire de travail
WORKDIR /app

# Copier requirements et installer les dépendances
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copier tous les fichiers du backend
COPY . .

# Entraîner le modèle pendant la build
RUN python model/train.py

# Exposer le port de l'API
EXPOSE 8000

# Lancer l'API
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]