# Coding for Social Impact - LDSO 2015/2016
## _Time 4 Cultural Innovation_ (Group 5C)
![TBMW Logo](http://i.imgur.com/CJK3ZH6.png?2)
### Product Vision
**Who's it for?**

For anyone, regardless of technological and entrepreneurial knowledge, that feels the need to improve the community with a project.

**What is our mission?**

The “Time 4 Cultural Innovation” is a product of social intervention that aims to help create and accomplish projects (dreams) with the help of a mentor.

**How is it unique?**

The emphasis is given to the creation of a Safe harbor to projects, with no compulsory deadlines, or other obligations. That means that people that have a dream but not have the skills can still realize them e.g. a client might need skills like marketing and a Mentor can connect them with people that have that skill.

Our product should make project planning easier, by making it possible for people with different skills to unite for a common goal.
As it aims to have more than just a peer to peer intervention it should be a change when compared to the traditional low level approach of Time Banking, by helping business and enterprise startups, programs, events.

Our product will make change inside Communities easier and possibly more far-reaching.

**How will it be developed?**

The project will consist of two parts: One part is to be developed in the client’s own website, made in Wordpress, and will have to send information to the CRM platform (Salesforce) being used by our client to store and visualize data regarding the teams and their “dreams”. 
The second part is a platform for "dream" management, made from scratch, that should have a clear and easy to use interface and allow for the "dream teams" to organize their dreams.

***

### Technological Architecture

For the implementation of this project, since it will have to be integrated in the client’s system (Wordpress) and communicate with another platform (Salesforce) for database purposes, we will use the same technologies as these systems: 

* PHP for general business logic and communication with Salesforce’s API. 
* HTML5 and CSS3 for their increased capabilities in terms of accessibility, browser compatibility and user forms interface and validation.

Regarding the dream management platform, the following technologies will be used:
* HTML5 and CSS3
* Javascript (including jQuery and AJAX)
* Django

### Logical Architecture

Our business logic for the dream management platform is divided into three main modules. The first one: **Profile**, where we members can change their personal information, view their messages and contact the Mentor. Then we have the **Team Management** module, here we can create teams, send invitations to other users to join the team, promote a team member to team leader or remove some member of the team. The last module, **Dream Management**, is related to the ability to create new dreams and visualize and manage project tasks. 
As an addional functionality, the Mentor will have access to all dreams and teams and a special page with a short compilation of various statistics. This way, the Mentor can be informed with the evolution of multiple projects, in a unified and practical manner.

![Logical architecture](http://i.imgur.com/ztbhoWt.png)

### Key Design Decisions

For the part of the project that we aren’t creating from the bottom up, since we are only implementing new functionalities to the client’s existing system, we need to preserve and maintain the whole coesive design that was already assigned to the product.


### Promotional Flyer

![](https://scontent-mxp1-1.xx.fbcdn.net/hphotos-xlp1/v/t1.0-9/12509128_215878095414304_8349987931771178818_n.jpg?oh=3bde15cdddae165504d7797b6035dbaf&oe=5748F08D)

### Promotional Video

https://www.youtube.com/watch?v=-VvSSsXI_so

***

### References

* [Salesforce Website](http://www.salesforce.com)
* [TimeBank Mahoning Watershed](http://tbmw.org)
* [Ioby](https://www.ioby.org)

### Project Team
_Group - 5C_

* Jéssica Namora - Scrum Master
* Sara Paiva - Surrogate Product Owner
* Sara Silva
* Teresa Matos
* Valter Silva

***