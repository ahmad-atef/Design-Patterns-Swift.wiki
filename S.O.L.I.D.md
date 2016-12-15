# S.O.L.I.D
The First 5 Principles of Object Oriented Design.
## S.O.L.I.D stands for:

When expanded the acronyms might seem complicated, but they are pretty simple to grasp.

    S – Single-responsiblity principle
    O – Open-closed principle
    L – Liskov substitution principle
    I – Interface segregation principle
    D – Dependency Inversion Principle

Let’s look at each principle individually to understand why S.O.L.I.D can help make us better developers.


# S
## Single-responsibility Principle
A class should have one and only one reason to change, meaning that a class should have only one job.

        protocol AreaCalculatorable {
            func calculateArea() -> Float
        }

We want to Calculate the areas of different shapes.
First We create class for Square.

        class Square : AreaCalculatorable{
            var radious : Float
            
            init(radious: Float) {
                self.radious = radious
            }
            
            func calculateArea() -> Float{
                return Float(radious * radious)
            }
        }
Then We create class for Circle.

        class Circle : AreaCalculatorable{
            var radious : Float
            
            init(radious: Float) {
                self.radious = radious
            }
            
            func calculateArea() -> Float{
                return Float(22/7 * radious * radious)
            }
        }

    We want to Calculate the summation areas for this shapes and print it in JSON or HTML format.

Single Responsibility Principle says that Each class has only One Job to perform.
So we should now build a class for ONLY ONE JOB which is SUM THE AREAS OF INPUT SHAPES, and code the WHOLE CLASS based on that Principle, ONE JOB FOR ONE CLASS. [[[ SINGLE RESPONSIBILITY FOR THE CLASS ]]] 

        class AreaCalculator {
            
            var shapes : [AreaCalculatorable]
            var totalAreas : Float = 0.0
            
            init (shapes : [AreaCalculatorable]){
                self.shapes = shapes
            }
            
            func calculateAllAreas() -> Float {
                for shape in shapes {
                    totalAreas += shape.calculateArea()
                }
                return totalAreas
            }
        }


