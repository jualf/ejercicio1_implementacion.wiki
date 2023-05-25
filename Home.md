Welcome to the ejercicio1_implementacion wiki!

Diagrama de clases 1:

![Diagrama de clases1](https://github.com/jualf/ejercicio1_implementacion/assets/102333561/67f320f6-24b8-40dc-8b88-1bbc56f6b67f)

El diagrama de clase que realice, consta de 7 clases las cuales se centran en la clase Serie ya que, siguiendo el enunciado del ejercicio, se deben mostrar las series con una determinada información. Como primera instancia se observa como las clases Actor y Directos heredan información de la clase Persona, es decir, obtienen los atributos de Nombre (tipo String), fotografía (tipo String) y una descripción (tipo String); estas clases (Actor y director) a su vez tienen relación de muchos a muchos ya que una serie puede tener varios actores y/o directores y viceversa pero, en la lógica que planteo, una serie debe tener (es decir existe) por un director por lo cual establezco una composición.   
Cada serie muestra los episodios de la misma por lo cual la relación es que una serie puede tener varios episodios pero una serie no puede existir sin episodios por lo cual se realiza una composición.
Finalmente varias series pueden estar en diversas plataformas por lo cual se establece una relación muchos a muchos y esta clase Plataforma puede existir o no mediante un plan (agregación) y cada plataforma puede tener varios planes. 