# Titanic Survival Prediction

Análisis exploratorio y predictivo del dataset Titanic con 891 pasajeros y 12 features.

## 🎯 Objetivo
Predecir la supervivencia de pasajeros del Titanic usando Machine Learning.

## 📊 Dataset
- **Registros**: 891 pasajeros
- **Features**: 12 variables (Pclass, Sex, Age, SibSp, Parch, Fare, Embarked, etc.)
- **Target**: Survived (0 = No, 1 = Sí)

## 🛠️ Tecnologías
- Python
- Pandas
- Scikit-learn
- Seaborn
- Matplotlib

## 📈 Proceso
1. **Limpieza de datos**
   - Imputación de 177 valores faltantes en Age con media
   - Eliminación de columna Cabin (77% missing)

2. **Feature Engineering**
   - LabelEncoder para Sex
   - OneHotEncoder para Embarked
   - Análisis de correlación entre features

3. **Modelado**
   - Random Forest Classifier
   - 100 estimadores
   - Train/Test split 80/20

4. **Evaluación**
   - Accuracy: ~82%
   - Feature Importances
   - Classification Report

## 🚀 Uso
```bash
jupyter notebook titanic_analysis.ipynb
```

## 📊 Resultados
- **Accuracy**: 82.12%
- **Feature más importante**: Sex (28%)
- **Segunda más importante**: Age (26%)
