# Contexte

## Évolution de l'application = complexité grandissante 

Dans l'univers du développement, il est normal qu'une application **grossit** en fonction de la demande.
Résultat, le développeur **peut avoir des difficultés** à implémenter justement les nouvelles fonctionnalités en raison de la complexité qui s'agrandit.

Pour pouvoir se retrouver et essayer de limiter les **effets de bords** durant le développement, il est d'une bonne pratique de pratiquer des **tests** (notamment des tests unitaires du côté du développeur).

## 2 façons de mettre en place des tests

### **1. L'approche classique**

Dans une **méthodologie classique** de développement, la création d'une application / d'une fonctionnalité se déroule de la manière suivante :

1. On procède à la **modélisation fonctionnelle** de l'application, en fournissant les **différents cas d'utilisation**
2. On procède ensuite à une **représentation / modélisation statique** de l'application, à l'aide d'un **diagramme de classes** par exemple
3. On procède à **l'implémentation technique** de la solution
4. **On teste sa solution** à l'aide de tests unitaires le plus souvent

### **2. L'approche agile : le TDD** 

Dans une méthodologie **agile** de développement, ce processus est **revu** où les tests vont se tenir à différents endroits (en fonction de la grandeur du projet) : 

#### **Premier choix : précéder la conception statique par les tests unitaires**

1. On procède à la **modélisation fonctionnelle** de l'application, en fournissant les **différents cas d'utilisation**
2. **On teste les différents cas possibles**
3. L'échec de chaque test pourra aboutir On procède ensuite à une **représentation / modélisation statique** de l'application, à l'aide d'un **diagramme de classes** par exemple
3. On procède à **l'implémentation technique** de la solution
