<a id="es"></a>
**ES** | [EN](#en)

# cpp

Los diez módulos de C++ de 42 (CPP00 a CPP09), de lo básico de las clases hasta los contenedores y algoritmos de la biblioteca estándar. Cada módulo es una serie de ejercicios que introduce un concepto del lenguaje. Es un proyecto de 42, escrito en C++98.

Nota: 100/100

## Tecnologías

- C++98
- Compilación con `c++` y `-Wall -Wextra -Werror`
- Un `Makefile` por ejercicio

[Módulos](#es-modulos) · [Inicio rápido](#es-inicio) · [Conceptos nuevos](#es-conceptos) · [Estructura](#es-estructura)

<a id="es-modulos"></a>
## Módulos

| Módulo | Tema | Ejemplos |
| --- | --- | --- |
| CPP00 | Clases, miembros y ámbitos | megaphone, PhoneBook, Account |
| CPP01 | Memoria, referencias y punteros a miembro | zombies, Harl |
| CPP02 | Forma canónica y sobrecarga de operadores | Fixed, un número de coma fija |
| CPP03 | Herencia | ClapTrap, ScavTrap, FragTrap |
| CPP04 | Polimorfismo, clases abstractas e interfaces | Animal, Brain, AMateria |
| CPP05 | Excepciones | Bureaucrat, Form, Intern |
| CPP06 | Conversiones de tipo y casts de C++ | ScalarConverter, Serializer |
| CPP07 | Plantillas | plantillas de función, Array |
| CPP08 | Contenedores y algoritmos de la STL | easyfind, Span, MutantStack |
| CPP09 | La STL aplicada | btc, RPN, PmergeMe |

<a id="es-inicio"></a>
## Inicio rápido

Hacen falta `make` y un compilador de C++. Cada ejercicio se compila por separado desde su carpeta. Con GCC, el CPP01/ex06 no compila por un aviso que `-Werror` convierte en error; con Clang sí: `make CC=clang++`.

```bash
git clone https://github.com/Kenobiiii/cpp.git && cd cpp
```

Compilar un ejercicio:

```bash
cd CPP00/ex00 && make
```

Ejecutarlo:

```bash
./megaphone "shhhhh damnit"
```

```console
SHHHHH DAMNIT
```

Otro ejemplo, la calculadora en notación polaca inversa del CPP09:

```bash
cd ../../CPP09/ex01 && make && ./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
```

```console
42
```

Limpiar los archivos generados:

```bash
make fclean
```

<a id="es-conceptos"></a>
### Conceptos nuevos

**Forma canónica ortodoxa.** En C++ una clase que gestiona recursos debe definir cuatro funciones especiales: constructor por defecto, constructor de copia, operador de asignación y destructor. Definirlas evita copias incorrectas y fugas de memoria. Aparece en casi todas las clases del proyecto:

```cpp
Bureaucrat();
Bureaucrat(const Bureaucrat& other);
Bureaucrat& operator=(const Bureaucrat& other);
~Bureaucrat();
```

**Referencias frente a punteros.** Una referencia es un alias de una variable ya existente: no puede ser nula ni cambiar a qué apunta. Un puntero sí. El CPP01 trabaja esa diferencia y cuándo conviene cada uno.

**Sobrecarga de operadores.** Permite que `+`, `<<` o `==` funcionen con tus propios tipos. En el CPP02 la clase `Fixed`, un número de coma fija, sobrecarga los operadores aritméticos y de comparación para comportarse como un número normal.

**Polimorfismo y clases abstractas.** Con funciones virtuales, una llamada sobre un puntero a la clase base ejecuta la versión de la clase real del objeto. Una clase abstracta define una interfaz que las hijas deben implementar. El CPP04 lo usa con animales y con el sistema de materias mágicas.

**Excepciones.** Son el mecanismo de C++ para señalar errores sin usar códigos de retorno. En el CPP05, `Bureaucrat` lanza excepciones propias cuando una nota se sale del rango permitido:

```cpp
class GradeTooHighException : public std::exception {
```

**Plantillas.** Permiten escribir una función o una clase una sola vez y usarla con cualquier tipo. El CPP07 termina con un contenedor `Array` genérico:

```cpp
template <typename T> class Array {
```

**La STL.** Los dos últimos módulos usan los contenedores y algoritmos que ya trae la biblioteca estándar (`vector`, `list`, `deque`, `map`, `stack`). El CPP09 cierra con PmergeMe, que ordena con el algoritmo de Ford y Johnson apoyándose en la secuencia de Jacobsthal.

<a id="es-estructura"></a>
## Estructura

```
CPP00/ ... CPP09/      un módulo por carpeta
  ex00/ ex01/ ...      un ejercicio por carpeta, cada uno con su Makefile
```

<a id="en"></a>
[ES](#es) | **EN**

# cpp

The ten C++ modules of 42 (CPP00 to CPP09), from the basics of classes to the containers and algorithms of the standard library. Each module is a series of exercises that introduces one concept of the language. It is a 42 project, written in C++98.

Grade: 100/100

## Technologies

- C++98
- Built with `c++` and `-Wall -Wextra -Werror`
- One `Makefile` per exercise

[Modules](#en-modules) · [Quick start](#en-quick) · [New concepts](#en-concepts) · [Structure](#en-structure)

<a id="en-modules"></a>
## Modules

| Module | Topic | Examples |
| --- | --- | --- |
| CPP00 | Classes, members and scope | megaphone, PhoneBook, Account |
| CPP01 | Memory, references and pointers to members | zombies, Harl |
| CPP02 | Canonical form and operator overloading | Fixed, a fixed-point number |
| CPP03 | Inheritance | ClapTrap, ScavTrap, FragTrap |
| CPP04 | Polymorphism, abstract classes and interfaces | Animal, Brain, AMateria |
| CPP05 | Exceptions | Bureaucrat, Form, Intern |
| CPP06 | Type conversion and C++ casts | ScalarConverter, Serializer |
| CPP07 | Templates | function templates, Array |
| CPP08 | STL containers and algorithms | easyfind, Span, MutantStack |
| CPP09 | The STL applied | btc, RPN, PmergeMe |

<a id="en-quick"></a>
## Quick start

You need `make` and a C++ compiler. Each exercise is built on its own from its folder. With GCC, CPP01/ex06 does not build because of a warning that `-Werror` turns into an error; with Clang it does: `make CC=clang++`.

```bash
git clone https://github.com/Kenobiiii/cpp.git && cd cpp
```

Build an exercise:

```bash
cd CPP00/ex00 && make
```

Run it:

```bash
./megaphone "shhhhh damnit"
```

```console
SHHHHH DAMNIT
```

Another example, the reverse Polish notation calculator from CPP09:

```bash
cd ../../CPP09/ex01 && make && ./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
```

```console
42
```

Remove the generated files:

```bash
make fclean
```

<a id="en-concepts"></a>
### New concepts

**Orthodox canonical form.** In C++ a class that manages resources should define four special functions: default constructor, copy constructor, assignment operator and destructor. Defining them avoids incorrect copies and memory leaks. It appears in almost every class of the project:

```cpp
Bureaucrat();
Bureaucrat(const Bureaucrat& other);
Bureaucrat& operator=(const Bureaucrat& other);
~Bureaucrat();
```

**References versus pointers.** A reference is an alias for a variable that already exists: it cannot be null or change what it points to. A pointer can. CPP01 works on that difference and when each one fits.

**Operator overloading.** It lets `+`, `<<` or `==` work with your own types. In CPP02 the `Fixed` class, a fixed-point number, overloads the arithmetic and comparison operators so that it behaves like an ordinary number.

**Polymorphism and abstract classes.** With virtual functions, a call through a pointer to the base class runs the version of the object's real class. An abstract class defines an interface that the children must implement. CPP04 uses it with animals and with the magic materia system.

**Exceptions.** They are the C++ mechanism to signal errors without return codes. In CPP05, `Bureaucrat` throws its own exceptions when a grade falls outside the allowed range:

```cpp
class GradeTooHighException : public std::exception {
```

**Templates.** They let you write a function or a class once and use it with any type. CPP07 ends with a generic `Array` container:

```cpp
template <typename T> class Array {
```

**The STL.** The last two modules use the containers and algorithms that the standard library already provides (`vector`, `list`, `deque`, `map`, `stack`). CPP09 closes with PmergeMe, which sorts with the Ford and Johnson algorithm, relying on the Jacobsthal sequence.

<a id="en-structure"></a>
## Structure

```
CPP00/ ... CPP09/      one module per folder
  ex00/ ex01/ ...      one exercise per folder, each with its Makefile
```
