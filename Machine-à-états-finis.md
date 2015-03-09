Ce wiki à pour but d'expliquer comment créer et utiliser une Machine à états finis (MEF, FSM en anglais) grâce au template C++ de l'ASTUPS.
# Créer un machine à état
## Créer les événements
La première étape de la création d'une machine à états est la définition des événements qui l'affecteront. Il est donc nécessaire de créer un énumération représentant ces événements
```cpp
enum events { <e1>, <e2>, ..., <en>};
```
## Créer les états
La deuxième étape est de créer les états. Pour ce faire, il est possible d'utiliser trois méthodes:
* Simple par utilisation de macro (actions par défaut)
* Personnalisée pour modifier le comportement (définitions de méthodes)
* Complète pour ajouter des fonctionnalités et des attributs (redéfinition complète)

### Méthode par Macro
Il faut tout d'abord définir le nom de l'état par la macro suivante: `STATE(<NomDeLEtat>);`.
Ensuite, il faudra sélectionner les actions par défaut qui seront effectuées, elle s'exécute respectivement à lorsque la machine à états entre dans un états et en sort. Les deux actions par défaut sont: soit afficher le nom de l'état dans lequel on entre, soit ne rien faire. Pour ce faire on utilisera l'une des deux macro:
```cpp
    // Action lors de l'entrée dans l'état
    PRINT_ONENTRY(<NomDeLEtat>);
    EMPTY_ONENTRY(<NomDeLEtat>);
    
    // Action lors de la sortie de l'état
    PRINT_ONEXIT(<NomDeLEtat>);
    EMPTY_ONEXIT(<NomDeLEtat>);
```
On peut éventuellement créer l'état avec une action sur l'état lancée dans un thread En utilisant la macro `STATE_ACTION(<NomDeLEtat>);` et en redéfinissant ensuite la méthode `void <NomDeLEtat>::action()` (voir ci après).

### Méthode par définition de méthode
Ici aussi on créera l'état grâce à la macro `STATE(<NomDeLEtat>);`. Ensuite, on ira redéfinir les deux méthodes OnEntry et OnExit de cette manière:
```cpp
	STATE(<NomdeLEtat>);

	// Action lors de l'entrée dans l'état
	void <NomdeLEtat>::onEntry()
	{
		// Code
	}

	// Action lors de la sortie de l'état
	void <NomdeLEtat>::onExit()
	{
		// Code
	}
```
### Méthode par redéfinitions complète de l'état
Si vous êtes amener à stocker des variables ou à ajouter des méthodes qui ne sont pas définies dans les macros, il faudra alors définir l'état comme une classe héritant de la classe abstraite `State`. Dans cette classe, 5 méthodes sont définies dont 2 à redéfinir (méthodes virtuelles pure). On procédera alors de la manière suivante:
```cpp
	class <NomdeLEtat> : public State
	{
		public:
			// Méthodes à redéfinir
			// Action lors de l'entrée dans l'état
			void onEntry()
			{
				// Code
			}

			// Action lors de la sortie de l'état
			void onExit()
			{
				// Code
			}
			
			// Méthodes pouvant être redéfinies
			// Retourne true si l'état a startAction/stopAction non vide
			virtual bool hasAction() 
			{
				return false;
			}
			
			// Démarre l'action
			virtual void startAction() 
			{
				// Code
			}
			
			// Termine l'action
			virtual void stopAction() 
			{
				// Code
			}
			
		private:
			// Attributs
	} <NomdeLEtat>;
```
## État initial et et table de transition
Une fois tout les états définis, il est nécessaire de déclarer l'état initial de la machine à états, pour cela, il faut utiliser la macro `INIT_STATE(<NomdeLEtat>);`

Pour terminer, il manque la table de transition. Elle est construite par association entre un état et un couple événement-état et se lit de la manière suivante _"lorsque l'on est dans < e1 > et que l'évenement < t1 > survient, change l'état pour < e2 >"_.
Pour écrire ces transitions, on utilisera des listes d'initialisation:
```cpp
    const std::map<State*, std::map<event, State*>> StateMachine::_transition_table = { {{<e1> ,{<t1>, <e2>}}, ... }};
```
La première accolade indique que l'on va initialiser la table de transition. Ensuite, on va mettre des accolade pour chaque couple `{état, liste de transition}`. La liste de transition est elle aussi initialisée avec une paire d'accoladeet enfin dans cette même liste, les couple `{evenement, etat}` seront eux aussi encadrés d'accolades. De qui nous donne : 
```cpp
{//Intialition de la table de transition
{<e1>, { // Initialisation d'une sous table de transition à partir de l'état <e1>
{<t1>,<e2>}, // Description de la transition: sur <t1> passer à <e2>
{<t2>,<e3>} // Description de la transition: sur <t2> passer à <e3>
}// Fin de l'initialisation de la sous table de transition
}// Fin de l'initialisation des transition provenant de <e1>
}; // Fin de l'initialisation de la table de transition
```