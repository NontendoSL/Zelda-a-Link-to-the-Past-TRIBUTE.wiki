_“The systematic process of checking to see whether a product or service being_

_developed is meeting specified requirements”._
   


###Purpose

The main goal in our QA department will be to make sure that our game meets certain

standards in order for it to be considered a decent quality game when the gold is released.
   


###Glossary

We will use certain abbreviations or specific vocabulary in order to economize the

communication. Ex: Bug, sprite, NPC, rattata, charmeleon, dragonite (bug categories), etc.
   


###Bug hierarchy
   


- Rattata: Bug that doesn’t affect gameplay at all and is difficult for the player to detect

(trivial). Ex: A certain frame in a NPC animation is inverted.
   


- Charmeleon: General bug that affects gameplay significatively. It does not produce a

crash. Ex: Certain collision tile does not match the sprites correctly.
   


- Dragonite: Bug that causes the game to crash or prevents the intended gameplay

progression. Ex: Game crash, softlock, etc.
   



###Organization

Our QA manager will be Albert Llopart. We will set our goals and standards so we can manage

our pre-stablished QA testing periods before every release. Every one of us will collaborate

under Albert’s guidance.

   


###Testing process

The basic workflow will consist on testing, finding and reporting new issues. When finding an

issue, the tester will use the “issues” tool in github in order to report the bug. A clear title and

an understandable description will be required in order for the developers to be able to

understand, recreate and fix the issue. This should be supported by either a screenshot or a

video if necessary.

The fixes of each bug will be implemented in the new build and the testers will check if it has

been successfully corrected. Then the process will start over again.