# Manual de Markdown

## Introducción
Markdown es un lenguaje de marcado ligero que facilita el formateo de texto sin necesidad de usar HTML. Es muy popular en la documentación de proyectos, en blogs y en la creación de archivos README en GitHub y GitLab, ya que permite crear contenido estructurado de manera sencilla y rápida.

## Indice
1. [Encabezados](#encabezados)
2. [Listas](#listas)
3. [Enlaces e Imagenes](#enlaces-e-imagenes)
4. [Citas de Codigo y Bloques de Codigo](#citas-de-codigo-y-bloques-de-codigo)
5. [Tablas](#tablas)
6. [Ejemplos Practicos](#ejemplos-practicos)

---

## Encabezados
Los encabezados en Markdown se crean usando el símbolo `#` seguido de un espacio. Cada nivel de encabezado agrega un símbolo adicional:

```markdown
# Encabezado Nivel 1
## Encabezado Nivel 2
### Encabezado Nivel 3
```
# H1
## H2
### H3


## Listas
```markdown
-   **Lista desordenada**: Usa `-` o `*` seguido de un espacio.
-   **Lista ordenada**: Usa `1.`, `2.`, `3.`, etc., seguido de un espacio.
```
- Elemento 1 de lista desordenada
- Elemento 2 de lista desordenada

1. Elemento de lista ordenada
2. Otro elemento de lista ordenada



## Enlaces e Imagenes
```markdown
 Enlaces: [Texto del enlace](URL)
En este caso: [Visita google](https://www.google.com)
```
[Visita google](https://www.google.com)

```markdown
Imagenes: ![Texto alternativo](URL_de_la_imagen)
En este caso: ![Logo de GitHub](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
```
![Logo de GitHub](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)


## Citas de Codigo y Bloques de Codigo

-   **Código en línea**: Usa comillas invertidas simples `` ` `` para código en línea.
  
      Ejemplo: Esto es `código en línea`.
      
      
- **Bloque de código**: Usa tres comillas invertidas ` ``` ` para un bloque de código.

```markdown
Como se escribiria: 
```python
def saludo(): 
	print("¡Hola, mundo!")
```
Resultado:
```python 
def saludo(): 
	print("¡Hola, mundo!")
```
Y asi con cualquier tipo de lenguaje



## Tablas

Las tablas en Markdown usan `|` para definir las columnas. Los encabezados y los separadores se crean con guiones `-`.

```markdown
| Encabezado 1 | Encabezado 2 |
|--------------|--------------|
| Contenido 1  | Contenido 2  |
| Contenido 3  | Contenido 4  |
```
Resultado: 
| Encabezado 1 | Encabezado 2 |
|--------------|--------------|
| Contenido 1  | Contenido 2  |
| Contenido 3  | Contenido 4  |


## Ejemplos Practicos

Aquí algunos ejemplos de cómo usar Markdown en proyectos reales:

-   **Lista de tareas**:

```markdown
- [x] Completar la práctica de Markdown
- [ ] Publicar en la wiki de GitHub
- [ ] Subir la memoria a Moodle
```
Resultado:
- [x] Completar la práctica de Markdown
- [ ] Publicar en la wiki de GitHub
- [ ] Subir la memoria a Moodle
