Voici la structure de base fournie par Monsieur Hüsser : [Image](https://image.noelshack.com/fichiers/2018/20/2/1526372868-photo-15-05-18-10-21-57.jpg)

Ci-dessous, sont listés les ajouts pour chaque classe.
### Joueur
Méthodes : 
```c++
string getNom();
int getNombreButs();
int getNiveauJoueur();
```

### Equipe
Méthodes : 
```c++
void AfficherPalmares();
int getNiveauEquipe();
int getPointEquipe();
void setPointEquipe(int);
```

Attributs : 
```c++
list<Joueur> listeJoueur;
int SommeNiveauEquipe;
int PointEquipe=0;
```

### Match
Méthodes : 
```c++
int getScoreHote();
int getScoreInvite();
bool getTermine();

void setScoreHote(int);
void setScoreInvite(int);
void setTermine();
```

### Championnat
Méthodes :
```c++
void finChampionnat();
void afficherClassement();
void computeClassement(Match&);
```

Attributs : 
```c++
string tabLieu[20];
```

Les constructeurs/destructeurs ne sont pas comptés mais doivent évidemment être implémentés.

**Une classe "tools" a été développée. Sa structure est décrite ci-dessous.**
### tools
Méthodes :
```c++
static double GoalMarque(int niveau);
static bool Compare(Equipe *&First, Equipe *&Next);
```
