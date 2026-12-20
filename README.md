# Transformer Factions Simulator


Project Title 

Name of the Application	: Transformer Factions Simulator

Section: Magnesium

Group Members: Sid Cabral, Seth Cruz, Nathan David

Date (Proposal Date): 11/16/26


# Project Description:

The Transformer Factions Simulator is a turn-based simulation game where players can create, customize, and play as a Transformer from different factions. Players can choose among various factions including the Autobots, the Decepticons, Dinobots, Maximals, Predacons, Terrorcons, and Mercenaries. 

Each Transformer has their own unique attributes, including name, height, speed, attack, defense, health, honor level, willpower, alt mode(s), weapon(s), victories, defeats, and overall status. These attributes will determine the respective Transformer's performance during battles based on their strength and weaknesses.

The game allows for players to experience simulated battles between different Transformers while utilizing their individual skills and faction attributes. Players can attack opponents, defend themselves from attacks, and use their own weapon(s) and abilities to defeat their enemies.

The application will contain several main components. The Transformer class will serve as the parent class containing the common attributes and methods shared by all Transfromers. The seven faction classes will then inherit from Transformer and have their own special ability. The Weapon class will contain information about each weapon, including its name and damage multiplier. The GameManager class will handle the main menu, player creation, faction selection, and starting the game itself. Lastly, the BattleSystem class will handle the battles, including player turns, enemy turns, and combat actions.

The intended target users of this application are Transformers fans, casual gamers, and people interested in turn-based simulation games. The age-rating set would be 7+. The application will allow users to explore different Transformer factions, customize their own characters, and experience battles and a projection of what it's like to be a Transformer.

To use the application. players will first have to access the main menu and either create their own Transformer or play as an already existing one. If they chose to create, they will then customize their character's attributes, select a faction, and choose their weapons and alt modes. After which, players can then enter a simulated battle against an enemy Transformer. During battles, players can choose actions such as to attack, defend, transform, or to use their faction ability. The system will then calculate damage, update the Transformer's health, and determine the winner once either Transformer is defeated.

The expected output of this application includes the customized Transformer, the selected faction and attributes, battle results, and updated victory and defeat records.

This simulator also aims to demonstrate Object-Oriented Programming (OOP) concepts, specifically inheritance, encapsulation, polymorphism, and method overriding. The parent class Transformer will contain common attributes and methods shared across all Transformers. Each individual faction class will inherit from this parent class and implement its own unique abilities and characteristics.


# Purpose and Need for application:

This application is intended to provide an interactive way for users to explore Transformer factions and experience turn-based battles. Instead of simply reading about different Transformers and their abilities only, users can also create their oen characters, customize their attributes, and observe how different characterisitics affect battle outcomes.


#NOTE: This is an unofficial website created purely for recreational and educational purposes. Transformers, its factions, and all related character and lore names are trademarks of Hasbro and Takara Tomy.

# Class Diagram
<img width="1291" height="610" alt="image" src="https://github.com/user-attachments/assets/87d69974-dae2-4e94-a17b-c7994d7afefb" />

--------------------------------------------------------------------------
A brief summary of the project description and the need for it.
Describes system components, features, and expected outputs clearly and logically. NOTE: Clearly described the elements(classes), their attributes and methods and how they will interact with each other.
Include the description as well of your target demographics as the user of your application. 
The description is then followed by the class diagram, depicting clearly what was described.
--------------------------------------------------------------------------

# Goals

The goal of the Transformers Faction Simulator is to develop an interactive and entertaining turn-based simulation game that allows the player to create, customize, and manage their own Transformers from different factions. 

The application aims to give an engaging battle experience through customizable character attributes, which will provide the player the freedom to customize the Transformer in their style, faction selection, providing the player to choose their role in the Transformers world, the faction also comes with specific abilities unique only to that faction, and lastly it wouldn't be a battle experience without combat mechanics. 

Through its character customization and combat mechanics, the application aims to provide an enjoyable simulation experience while demonstrating the practical application of Object-Oriented Programming concepts.

--------------------------------------------------------------------------
Describe the long term outcomes of your project followed by a couple of objectives to meet the goals stated in this paragraph
--------------------------------------------------------------------------
# Objectives

Objective 1: Create a character customization system that enables players/users to make their own Transformer, assign their attributes, select their factions, and configure their alternate modes and weapons


Objective 2: Implement a turn-based battle system that allows the Transformers to attack, defend, and use their unique abilities based on their customized attributes and faction characteristics 


Objective 3: Make a character statistics and record-keeping system that will track the Transformer's victories, defeat, health, and battle status
