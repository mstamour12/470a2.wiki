
/*	Names:	Mitchell Saint Amour	Class:	CPS 470
		Chase Nouhan		Assignment: A2
		Charles Chiejina	Started: Jan 26, 2017
	Section: 22317243		Due:	Jan 31, 2017
	Credit: 10 points

	Problem: This program implements a singly linked list,
	ordered in decreasing order by the frequency of number
	occurences, where a random number from 1-53 is generated
	100,000 times. This is accomplished using an array of
	node type, where nodes contain three elements: the event
	number (1-53), the frequency that event number was
	generated, and a pointer to the next entry in the list.

	Constraints: 1. No header node for the list
	2. Must adhere to all specifications (provided functions,
	parameters, descriptions of the functions, etc.)
	3. No line wraparound, must keep line lengh under 72
	characters.
	4. No mixing of code and comments.

	Solution: The structure for the singly linked list was
	implemented with a one-dimensional array of type node.
	The array itself as well as the node type were both global
	to all functions throughout the program. After getting a
	unique seed, a random number was generated from 1-53.
	The program then iterates through the list, searching for
	either that same event number already in the list or for
	the end of the list so the event may be inserted. Once
	a position was found, the case of inserting vs.
	incrementing frequency was handled by the insertevent()
	function. If there was a frequency incrementation, the
	frequency of the previous nodes were evaluated to determine
	if the nodes needed to be switched to stay in decreasing
	order. Once 100,000 numbers are generated, the ordered
	list is printed to stdout(). Finally, the nodes are freed
	back into memory one at a time.

	Data structure used: One dimensional array of type node.

	Functions used:
	 displayevents();
	 freelist();
	 freenode();
	 getnode();
	 initpool();
	 insertevent();
	 nextevent();
	 srchevent();
	 srchfreq();
*/

#include <stdio.h>

#define POOLSZ 53
#define NEVENTS 100000


struct olnode {
   int eventnr;
   int eventfq;
   struct olnode *next;
};
typedef struct olnode olnode;

olnode pool[POOLSZ];
olnode *avail;


main() {
   srand(time(NULL));
   void initpool();
   initpool();
   int i = 0;
   olnode *list = pool;
   int nextevent();
   int insertevent(olnode **list, int event);
   while(i < NEVENTS)
   {
      if(insertevent(&list, nextevent()))
         i++;
   }
   void displayevents(olnode *list);
   displayevents(list);
   void freelist(olnode **list);
   /*//freelist(&list);
   //displayevents(list);*/
}

/*	Initialize the array of nodes to link in a single direction
	through the array. The final node of the array will have
	its pointer pointing to NULL. Set global variable of next
	available node to the front of the array.
*/

void initpool() {
   int i;
   for(i = 0; i < POOLSZ-1; i++)
   {
      pool[i].next = &pool[i+1];
   }
   pool[i].next = NULL;
   avail = pool;
}

/*	Generates and returns a random integer from 1-53, to be used
	in generating event numbers to be counted in the array.
*/

int nextevent() {
   return ((rand() % 53) + 1);
}

/*	Takes the starting node for our list and iterates through to
	place the newly-generated event. If a node is found with a
	matching event number, the frequency for that event node will
	be increased and the nodes will be reorganized if necessary.
	If a current node with a matching event number is not found,
	it will be placed at the end of the list with a starting
	frequency of 1. Returns a 1 on success or a 0 on failure.
*/

int insertevent(olnode **list, int event) {
   void getnode(olnode **ptr);
   if(!((*list)->eventnr))
   {
      printf("List empty, inserting now\n");
      avail->eventnr = event;
      avail->eventfq = 1;
      getnode(list);
      return 1;
   }
   if((*list)->eventnr == event)
   {
      (*list)->eventfq++;
      return 1;
   }
   void srchevent(olnode *list, int xevent, olnode **current, 
      olnode **previous);
   olnode *current, *previous;
   srchevent(*list, event, &current, &previous);
   if((*current).eventnr == event)
   {
      if((*previous).eventfq > (*current).eventfq)
      {
         (*current).eventfq++;
         return 1;
      }
      (*current).eventfq++;
      olnode temp = *current;
      (*current).eventnr = (*previous).eventnr;
      (*current).eventfq = (*previous).eventfq;
      (*previous).eventnr = temp.eventnr;
      (*previous).eventfq = temp.eventfq;
      return 1;
   }
   if((*current).eventnr == 0)
   {
      avail->eventnr = event;
      avail->eventfq = 1;
      getnode(&current);
      return 1;
   }
   return 0;
}

/*	When the available node has been loaded with the event number
	and frequency, and the insert position has been identified,
	this method will place the information into the list and
	increase the position of the available pointer by 1. Once all
	positions in the array are filled, avail will be left with a
	value of NULL.
*/

void getnode(olnode **ptr) {
   *ptr = NULL;
   if(avail != NULL) {
      *ptr = avail;
      avail = avail->next;
   }
}

/*	This function scans the existing list and will either point
	to a node with an event number matching the one generated or
	will point to the correct place in the list for a new node to
	be inserted.
*/

void srchevent(olnode *list, int xevent, olnode **current, 
   olnode **previous) {

   *previous = list;
   *current = (*previous)->next;
   while(((*current)->next)->eventnr)
   {
      if((*current)->eventnr == xevent)
         break;
      if((((*current)->next)->next) == NULL)
      {
         if((*previous)->eventfq != (*current)->eventfq)
            *previous = *current;
         *current = (*current)->next;
         return;
      }
      if((*previous)->eventfq != (*current)->eventfq)
         *previous = *current;
      *current = (*current)->next;
   }
   if((*current)->eventnr == xevent)
      return;
   *previous = *current;
   *current = (*current)->next;
   return;
}

/*	Iterates through the list to find either a specified
	frequency to point to or, if no none yet exists with
	that frequency, will point to the frequency just larger
	than the specicified frequency, of NULL if the
	specified frequency is the largest in the list (ie
	that node would go first in the list).
*/

void srchfreq(olnode *list, int xfrequency, olnode **current) {
   (*current) = list;
   if(((*current)->next)->eventnr)
   {
      if(((*current)->next)->eventfq < xfrequency)
         return;
      while(((*current)->next)->eventfq > xfrequency)
      {
         *current = (*current)->next;
      }
   }
   return;
}

/*	Prints the contents of the list to stdout() in the order
	that they appear in the list, and formatted to be no moew
	than 72 characters before forcing a new line.
*/

void displayevents(olnode *list) {
   int i;
   if(&pool[52] == NULL)
   {
      while(((*list).next)->eventnr)
      {
         i = 0;
         while(i < 4)
         {
            printf("%d:\t%d, ",(*list).eventnr, (*list).eventfq);
            list = (*list).next;
            i++;
         }
         printf("\n");
      }
      printf("%d:\t%d, ",(*list).eventnr, (*list).eventfq);
   }
   else
   {
      while((*list).next)
      {
         i = 0;
         while(i < 4)
         {
            printf("%d:\t%d, ",(*list).eventnr, (*list).eventfq);
            list = (*list).next;
            i++;
         }
         printf("\n");
      }
      printf("%d:\t%d\n", (*list).eventnr, (*list).eventfq);
   }
}

/*	Returns the entire list back to the system, one node at
	a time.
*/

void freelist(olnode **list) {
   void freenode(olnode **tofree);
   olnode **current;
   current = list;
   while((*current)->next)
   {
      *current = (*current)->next;
   }
   freenode(list);
}

/*	Returns the passed node back to the pool of available
	nodes. Passed node is NULL after this operation.
*/

void freenode(olnode **ptr) {
   if(*ptr != NULL)
   {
      (*ptr)->next = avail;
      avail = *ptr;
      *ptr = NULL;
   }
}
