# Inhalt 

- [Problem](#problem)
- [Lösung](#lösung)
- [UML Diagram](#uml-diagram)
- [Vorteile, Nachteile](#vorteile-nachteile)
  
---

# Problem
Collections sind einer der häufigsten verwendeten Datentypen in der Programmierung. 
Nichtsdestotrotz ist eine Sammlung nur ein Container für eine Gruppe von Objekten. Die meisten Sammlungen speichern 
ihre Elemente in einfachen Listen. Einige von ihnen basieren jedoch auf Stacks, Trees, Graphen und anderen komplexen Datenstrukturen.

Aber egal wie eine Sammlung strukturiert ist, sie muss eine Möglichkeit bieten, auf ihre Elemente zuzugreifen, damit andere Codes 
diese Elemente verwenden können. Es solle eine Möglichkeit geben, die einzelnen Elemente der Sammlung zu durchlaufen,
ohne immer wieder auf die selben Elemente zuzugreifen.

Bei einer Collection, die auf einer Liste basiert, mag das einfach klingen. Sie durchlaufen einfach eine Schleife über alle Elemente.
Aber wie durchläuft man sequentiell die Elemente einer komplexen Datenstruktur wie dies eines Trees. An einem Tag kann 
man mit Traversieren in die Tiefe eines Trees gehen, aber am nächsten Tag möchte man in die Breite Traversieren oder einen 
zufälligen Zugriff auf die Baumelemente ausführen.
Das Hinzufügen von immer mehr Traversierungs-Algorithmen zur Collection verwischt allmählich die Hauptaufgabe, 
nämlich die effiziente Datenspeicherung.

# Lösung
Die Hauptidee des Iterator Pattern besteht darin, das Durchlaufverhalten einer Collection in ein separates
Objekt zu extrahieren, das als Iterator bezeichnet wird.



# UML Diagram

![markdown logo]("[D:\reposD\Design_Pattern_Schule\Iterator\iterator.png](https://github.com/Koll3g/DesignPatterns/blob/main/Iterator/iterator.png)" "UML")
<!-- 
```mermaid
classDiagram
    
    IIterator <|-- Client
    IAggregate <|-- Client
    IAggregate <|-- ConcreteAggregate
    IIterator <|-- ConcreteIterator
    ConcreteIterator <|.. ConcreteAggregate
    ConcreteAggregate <|-- ConcreteIterator
    
    class Client{
       
    }
    class IAggregate{
        <<interface | abstractCollection>>

        +CreateIterator()
    }
    class IIterator{
        <<interface | abstractIterator>>

        +First()
        +Next()
        +IsDone()
        +CurrentItem()
    }
    class ConcreteAggregate{
        <<collection>>

        +CreateIterator()
    }
    class ConcreteIterator{
        <<iterator>>
    }
``` -->

# Vorteile, Nachteile 

## Vorteile
- Dadurch, dass man die Traversale-Algorithmen in verschiedenen Klassen auslagern kann, ist die Single Responsibility Principle gegeben.
- Man kann neue Typen von Collection und Iterationen implementieren und sie an bestehenden Code übergeben, ohne etwas zu ändern.
- Man kann über die selbe Collection parallel iterieren, da jedes Iterationsobjekt seinen eigenen Iterationsstauts enthält.
- Aus dem selben Grund kann man eine Iteration verzögern und sie bei Bedarf fortsetzen.

## Nachteile
- Das Anwenden dieses Patterns kann ein Overkill sein, wenn die Anwendung mit einer einfachen Collection arbeitet.
- Ein Iterator kann in einigen Situation ineffizient sein, als das direkte Durchgehen von Elementen einiger spezialisierten Collection.