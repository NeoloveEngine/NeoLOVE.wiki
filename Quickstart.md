# Quickstart
<sub>***This guide assumes that you've already installed NeoLOVE and added it to PATH***</sub>
<hr>

**Everything in NeoLOVE is in very early development is subject to change**      <sub>especially with error handling!</sub>

### Full API references
- [Runtime and Globals](Runtime-and-Globals)
- [App Module (`app`)](App-Module)
- [ECS Module (`ecs`)](ECS-Module)
- [Transform Module (`transform`)](Transform-Module)
- [Core Module (`core`) and `Color4`](Core-Module)
- [Assets Module (`assets`)](Assets-Module)
- [Audio Module (`audio`)](Audio-Module)
- [Input Module (`input` / `userInput`)](Input-Module)

### Creating a new project
Open a new terminal and run the command:
```bash
neolove new project_name
```
where `project_name` is the name of your project. Once you've ran this command, you should see a new folder in the directory you ran this command in that has the same name as the project you've created.

### Running a project
```bash
cd project_name
neolove run
```
This will begin running your project. If you are using stock settings then an empty window should appear (perhaps with an FPS counter) and the terminal should log `Hello, project_name!` or whatever you made your project name.
<img width="1294" height="413" alt="image" src="https://github.com/user-attachments/assets/7caffc94-ffe9-4052-b7f3-e92c9af794c7" />

### ECS (Entity, Component, System)
NeoLOVE uses an ECS system (unlike LOVE) where everything is an entity which can have components which can cause behaviours/control other components and/or the entity. Systems are also present in ECS, however we'll touch on that a bit later.

#### Creating an Entity
NeoLOVE automatically comes with a root object, which can be accessed with `ecs.root` (a reference to the root object), which should be used as the default parent in the hierarchy for most entities.
The hierarchy starts with the root object, and then can have infinite\* <sub>as many as your computer can handle</sub> children and descendants. Imagine the hierarchy as a tree, and it can have branches, which can also have branches, which can also have branches, and so on, that represent entities. An entity that "branches" off of another one is called a child, and the one that it branches from is called a parent. Parents can also be children too and can also have as many children\* as needed.

```luau
local myEntity = ecs.newEntity("entityName", ecs.root, 50, 50)
``` 

The snippet above will assign the variable `myEntity` to a brand new entity called "entityName", parented to the root object, and has the x and y values of 50.
If you rerun the game now, nothing will happen. This is because we haven't added any components to the entity.
What we need to do is add a ***core component*** to the entity. To render basic shapes, you would use the component `Rect2D` (rectangle 2d) for this.
```luau
local myEntity = ecs.newEntity("entityName", ecs.root, 50, 50)
local myRenderer = ecs.addComponent(myEntity, core.Rect2D)
```
If you were to open the game now you, would still see... nothing! That's because we haven't assigned a colour to the renderer, and the default is white (and so is the background).
<img width="902" height="738" alt="image" src="https://github.com/user-attachments/assets/1557e3d8-5504-4791-b7c1-f3b82db449b6" />
To fix this, we can assign a colour value to the renderer component, as demonstrated in this code snippet
```luau
local myEntity = ecs.newEntity("entityName", ecs.root, 50, 50)
local myRenderer = ecs.addComponent(myEntity, core.Rect2D)
myRenderer.color = Color4(0, 0, 0)
```
This assigns a black colour to the renderer and should output something like this when you run it:
<img width="902" height="738" alt="image" src="https://github.com/user-attachments/assets/6d55ba21-9d38-4a97-8b2c-ed3a8120f105" />

#### Creating a component

Create a new folder in your project called "components" and then create a new file in there called `mover.luau` and paste this into the mover module
```luau
return {
    awake = function(entity, component)
        component.direction = 1
        component.min = 20
        component.max = 400
        component.speed = 150
    end,
    update = function(entity, component, dt: number)
        entity.y += component.direction * component.speed * dt
        if entity.y < component.min or entity.y > component.max then 
            component.direction *= -1
        end
    end
}
```
What this module does is return a component where:
 - upon starting (in the awake function) assign values for the direction, min y, max y, and speed
 - create update event that handles the movement of the entity
Now if you run the project, you will see the block move up and down at a consistent pace
<img width="902" height="738" alt="image" src="https://github.com/user-attachments/assets/8ae6d61e-43c5-4004-93cb-27721bcf13ca" />

### Input module
NeoLOVE exposes user input as a global table named `input` (alias: `userInput`).

Common functions:
- `input.isKeyDown("w")`
- `input.isKeyPressed("Space")`
- `input.isKeyReleased("Enter")`
- `input.isMouseDown("left")`
- `input.isMousePressed("left")`
- `input.isMouseReleased("right")`
- `input.getMouseWheel()` -> returns `(x, y)`
- `input.getLastKeyPressed()` -> returns last key or `nil`
- `input.getCharPressed()` -> returns next typed char or `nil`

Example:
```luau
ecs.addSystem({
    update = function(self, dt)
        if input.isKeyDown("a") then
            myEntity.x -= 200 * dt
        end
        if input.isKeyDown("d") then
            myEntity.x += 200 * dt
        end
        if input.isMousePressed("left") then
            print("Clicked!")
        end
    end
})
```
