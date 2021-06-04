# Знаходження шляху в лабіринті

Розроблена програма, що опрацьовує лабіринт у форматі списку списків. Головний клас - ```PathFinder``` отримує 2 ключових параметри: координати початку (входу) лабіринту та його координати кінця лабіринту (виходу) і також є 3 додаткові параметри:
- **maze** - користувач може передати готовий лабіринт у форматі списку списків
- **path** - якщо не дано готовий лабіринт maze, користувач може вказати шлях до текстового файлу із заданим лабіринтом
- **draw_maze** - булеве значення, відповідає за графічне представлення проходження лабіринту за допомогою бібліотеки ```turtle```. Дефолтне значення - ```False```.

Головний метод класу - ```find_path()```, саме він містить алгоритм знахдження шляху від стартової точки до фінішної. Алгоритм працює за принципом backtracking:
```
current_position = start_position
stack add current_posotion
mark curr_cell as a path
while current_position != exit_position:
    check if neighboring cells are unvisited (up, right, left, bottom)
    if neighboring cell is unvisited:
        mark it as path
        current_position = unvisited_cell
        add it to the stack
    elif all neighboring cells are visited or are walls:
        pop last position from the stack
        set popped cell as used cell
```
Для підтримки роботи головної функції було розроблено допоміжні методи, а саме:
- _exit_found(current_pos)** - перевіряє чи поточна позиція є виходом з лабіринту
- **_valid_move(current_pos, move)** - перевіряє можливу позицію на валідність (чи вона є в межах лабіринту, чи не є відвіданою, чи не є стіною)
- **get_cell(position)** - повертає клітинку з лабіринту за заданою позицією
- **set_cell(position, value)** - встановляє на задану позицію в лабіринті задане значення
- **__str__** - метод розроблений для дебагінгу, але також користувач може прінтити лабіринт, якщо не використовує параметр ```draw_maze```
- **box*** - допоміжний метод, малює піксельну репрезентацію лабіринту, в саме його елементи, які є квадратами. (black for the wall, white for unvisited cell, green for path, and red for cells that were visited but don't lead to the exit from the maze)
- **build_maze*** - головний метод, будує графічну репрезентацію проходження лабіринту за допомогою бібліотеки **turtle**.
> код для методів box, build_maze був часктково взятий [звідси](https://trinket.io/python/6ec2ecb76b)

Додатково був реалізований модуль зі стеком, який працює на основі списку.

### Приклад запуску і роботи програми
**Варто зазначити:**
- стіна позначається як `*`
- невідвідана позиція як ` `
- шлях як `o`
- невалідний шлях як `-`

```
>>> p = PathFinder((4, 1), (4, 3), path="path_finder/mazes/maze.txt)
>>> p.maze
*****
* * *
* * *
*   *
* * *
>>> p.find_path()
>>> p.maze
*****
*-*-*
*-*-*
*ooo*
*o*o*
```
**так виглядає пройдений лабіринт з файлу ```maze3.txt```** з використанням бібліотеки turtle:
<br>
![img of maze with found path](https://github.com/Ostap2003/backtracking-team-project/blob/main/img/maze_solution.png)