# Mediator: control del flujo para el diseño de un elemento

![Untitled](https://user-images.githubusercontent.com/27536621/235347477-0a33b1d2-7662-42ef-afe9-bd0811d38f7e.png)

Es un patrón de diseño de comportamiento; sirve para reducir las dependencias entre objetos; restringiendo la comunicación directa entre estos.

Los objetos se ven forzados a colaborar vía mediador.

## problema

al momento de diseñar un elemento estructural, se utilizan: cargas a las que se somete el elemento, material que compone el elemento (acero, concreto reforzado) y el tipo de elemento que se está diseñando. 

Cada uno de estos componentes debe cumplir con algunos criterios que son responsabilidad de la norma de diseño aplicada.

## cómo implementarlo

1. Identificar el grupo de clases que se requieren, que estarían fuertemente acopladas, de no aplicarse el patrón de diseño
2. Declarar la interfaz mediadora y describir el protocolo de comunicación entre el mediador y los componentes
3. Implementar la clase concreta mediadora. Esta clase se beneficiará de almacenar referencias a todos los componentes que gestiona
4. Los componentes deben almacenar una referencia al objeto mediador. La conexión se establece normalmente en el constructor del componente, donde un objeto mediador se pasa como argumento.

## propuesta

### Zapata de concreto reforzado

# Recursos

[UML notes](https://www.notion.so/UML-notes-81c364ab37ea4fe1971e73e3c2b81ade)

[Mediator](https://refactoring.guru/design-patterns/mediator)