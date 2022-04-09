# Introduction to Azul

Azul is a really fun game. In the game Azul, players take turns drafting colored tiles from suppliers to their player board. Later in the round, players score points based on how they've placed their tiles to decorate the palace. Extra points are scored for specific patterns and completing sets; wasted supplies harm the player's score. The player with the most points at the end of the game wins.(https://boardgamegeek.com/boardgame/230802/azul)

<img src="https://cf.geekdo-images.com/tz19PfklMdAdjxV9WArraA__imagepage/img/K2rwaCiB7-p41iVG3_BCdUDBo8o=/fit-in/900x600/filters:no_upscale():strip_icc()/pic3718275.jpg" alt="Azul Box" width="200"/>
<img src="https://cf.geekdo-images.com/h4v9mAI2DurBCMpwnLyjaA__imagepage/img/l-YITAzCWCfO9eeMaklnwRewFfc=/fit-in/900x600/filters:no_upscale():strip_icc()/pic3720015.jpgg" alt="Azul Box" width="200"/>

# The Problem

Azul is really fun with other people. I especially love to play it with my mom, but she lives in Washington. There are versions of it online but no versions in app form. 

# Solution

We would build an AWS server (running on Fargate or using Lambda and DynamoDB) that could manage two player games on android apps probably running on nodejs. We could probably use the native java framework for the front end if that's what everyone knows but I'm sure there is a better option.

# Team

- Calvin Fischer (Chief architect, Backend lead)
- Cole Monson (UI/UX lead)
- Cameron Haar (Project Manager)
- David Roy (Front End Design)

# Status Reports
- [Jan 29](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=0&single=true)
- [Feb 5](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=795975718&single=true)
- [Feb 12](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=223590886&single=true)
- [Feb 19](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=1901616711&single=true)
- [Feb 26](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=2108688335&single=true)
- [Mar 5](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=2072878963&single=true)
- [Mar 12](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=1995640592&single=true)
- [Mar 19](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=2144248410&single=true)
- [Apr 2](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=407262508&single=true)
- [Apr 9](https://docs.google.com/spreadsheets/d/e/2PACX-1vQFyhoppIU8DKgH5AUfKcgU2Kuak_4sNpZmLkXEsKosLWA_2zd7da6YMrNhvWTlqvRzEyEowQOAjqQ4/pubhtml?gid=523291938&single=true)

# Deliverables

- [Org chart](https://drive.google.com/file/d/1oF-6Rg9x7qIHJ_jWzxS4sYEM4a-JfjZs/view?usp=sharing) + [Roles/Responsibilities Doc](https://docs.google.com/document/d/e/2PACX-1vQoWiCT95MgiV0N2LeLuwVgMi6qkz9K5Ss23AXqhNTpSBBkagV1k0nYpatZqqiXi858b1vwFeBn8CGf/pub)
- [Requirements Doc](https://docs.google.com/document/d/e/2PACX-1vQ1b8YbQxe5L-0KN0w7YgLB3OAhtL1LEjPP4DCul_tOOFdrpZpo_5s6qHsv0HHewP3nfJs3-8mCQ2se/pub)
- [Pert Chart](https://drive.google.com/file/d/1KLaKU9zAtgsbSrCdaOPMmhSFMFuYqiCz/view?usp=sharing) + [Gantt Chart](https://drive.google.com/file/d/1vBo-So0k56J1rFOvulCVN5WVkM6Sk-PO/view?usp=sharing)
- [Architecture and Design Doc](https://docs.google.com/document/d/e/2PACX-1vRbekcyg4HSZnzaWG9DFdv52ozx-ojGcAuE9gedSrJ_HX0Gu8iJhKt35fq67ev2DWqm11CV0Fmkmxpc/pub)
- [Test Plan](https://docs.google.com/document/d/e/2PACX-1vS0vzOPCAtQvZswJWNdEPUqA5gM_n_9towJulE0KCdZ6g1K3w1y-nWV8eTyVhpPdLknj58mjWz_aEB7/pub)