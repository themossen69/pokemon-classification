# Classificació de Tipus de Pokémon amb Tècniques d'Apranentatge Computacional

Aquest projecte implementa un flux complet d'anàlisi de dades, preprocessament, entrenament de models de classificació binària i avaluació d'aquests per tal de predir el tipus de Pokémon utilitzant diverses tècniques d'Aprenentatge Computacional. L'objectiu és construir un sistema capaç de determinar el (o els) tipus d’un Pokémon basant-se en les seves estadístiques, característiques físiques i atributs numèrics, així com analitzar quines variables són més importants segons cada tipus.

El codi principal es troba al fitxer `main.ipynb`, mentre que les dades originals utilitzades són al fitxer `pokemon.csv`.


## Contingut del projecte

El notebook principal `main.ipynb` conté:


### 1. Exploració i neteja de les dades

+ Càrrega del dataset `pokemon.csv`
+ Detecció i tractament de: 
    + valors no numèrics
    + formes especials com **Minior**
    + valors faltants (*height* i *weight*)
    + Pokémon sense gènere
+ Eliminació de columnes no útils (*name*, *japanese_name*, *classification*, *abilities*, etc.)
+ Conversió de totes les característiques a valors numèrics
+ Creació d'una variable objectiu per cada tipus (`is_<type>`).


### 2. Visualització

+ Histograma del recompte de tipus
+ KDE plots per veure la distribució de les característiques per tipus
+ Matrius de correlació i *heatmaps*


### 3. Entrenament i tria de models

1. Es defineix una *grid de paràmetres* específica per a cada classificador per trobar els paràmetres adients per cada tipus de Pokémon.

2. Ús de `GridSearchCV` amb mètrica $F_\beta$ amb $\beta=2$.

3. Selecció del millor model per a cada tipus amb *cross validation* i mininitzant l'*overfitting* amb una tolerància variable depenent del *f2 score* obtingut a validació.


### 4. Agrupament de models

Creació d'una classe `TypeOVA` que ajunta els models de cada tipus per predir el tipus de Pokémon donades les *stats*, creant així un classificador *one-vs-all*.


## *Dataset*: `pokemon.csv`

Conté totes les dades originals dePokémonutilitzades:
+ Estadístiques base (HP, Attack, Defense, etc.)
+ Tipus primari i secundari
+ Habilitat, forma, atura, pes, proporció de gènere, etc.


## Com executar el projecte

1. Assegura't que Python estigui instal·lat. Testejat amb Python 3.14.

2. Instal·la totes les dependències:

    ```bash
    pip install -r requirements.txt
    ```

3. Obre `main.ipynb` i executa les cel·les en ordre.


## Llibreries utilitzades

+ **Pandas, Numpy**: gestió de dades
+ **Matplotlib, Seaborn**: visualització
+ **Scikit-Learn**: models clàssics i GridSearch
+ **SHAP**:interpretabilitat de models
+ **SciPy**: Funcions auxiliars
