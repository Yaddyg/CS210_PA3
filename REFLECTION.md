# PA3 Reflection

## 1. The [] trap
If someone changed the indexOf method to return index_[name], the method's fail check would never happen.
If the name that gets looked up is not in the map, it gets inserted with the default value of 0, and 0 is returned. 
So for any name not in the network, the program would return 0 instead of -1, bypassing the error check designed to catch names that aren't in the network.
The extra name stays in the map, and any other lookups for names not already in there also get piled into the map with the value 0. An example from my network: 
if we looked up index_["yad"], it would return 0 and add a new entry yad → 0. That's Michael's vertex number, so the program would treat me as Michael. And lord knows I'm not michael. 
Asking for the degrees of separation from me to Stanley would print Michael's 5-step path instead of an error.
Since every bad lookup adds a fake entry, Names in index in the network stats would stop matching People



## 2. Two shortest paths
The path my program prints is Kai -> Luz -> Milo -> Nia. In the SDSU text file, FRIENDS Jade Kai is added before FRIENDS Kai Luz, so addEdge gives Kai the chain Luz -> Jade because of its front-only insertion.
BFS processes neighbors in chain order, so Luz is enqueued and dequeued before Jade. Luz reaches Milo first and becomes his parent. When Jade reaches Milo later, Milo has already been seen, so BFS skips him and keeps the first parent it found.
Following the parents back from Nia goes through Milo and Luz, which is why the Luz path is printed.

## 3. BFS or DFS
BFS explores like a ripple in a pond: it visits the closest people first, so everyone 1 step away, then 2, then 3, and so on. DFS dives from top to bottom, like a lightning strike grounding from the sky. 
It commits to one path and goes as deep as it can before stepping back and trying the next. BFS makes the most sense for degrees of separation, because the first time it reaches someone is guaranteed to be by the fewest friendships, since everyone closer was already visited in an earlier wave. 
DFS has no such guarantee. For example, imagine a circle network of A through E, with friendships A–B, B–C, C–D, D–E and E–A, where B comes first in A's chain. BFS finds both B and E in its first wave from A, so it prints A -> E, 1 degree.
DFS goes to A's first friend, B, and keeps diving through C and D before finally reaching E, so it prints A -> B -> C -> D -> E, 4 degrees, even though A and E are direct friends.

## 4. Big O
degreesOfSeparation is O(V + E). BFS visits each person (vertex) at most once, and when a person is dequeued it walks their whole chain once. Since every friendship appears in two chains, the chains have 2E nodes total. Adding the O(V) reset loop and the O(V) path rebuild still gives O(V + E).
On average, each lookup in index_ is O(1). load does one lookup for each of the P PERSON lines and two lookups for each of the F FRIENDS lines, so the total is O(P + F).
If every name landed in the same bucket, the hash function would be sending every name to one place, so the table would become one long linked list of P names. Every lookup would have to walk that list, making each one O(P) instead of O(1). 
The P PERSON lines would cost O(P²), and the F FRIENDS lines (2 lookups each) would cost O(F·P), so load would be O(P² + F·P).

## 5. Double pointers
Both adj_ and choices_ are arrays of pointers on the heap, where each slot points to something else on the heap. Both use the same cleanup pattern: delete what each slot points to, then delete[] the array itself.
The difference is what one slot leads to. Each adj_ slot is the head of a linked chain of nodes, so one slot can lead to many friends, and the chain grows with every addEdge call. 
In PA2, each choices_ slot pointed to one specific scene, the one that choice would take you to as the player. Also, PA2 choices only went one way, but friendships are undirected, so each friendship is stored in both people's chains.
adj_ has one slot per person, and the slot index is that person's vertex number. The number of friendships doesn't decide the number of slots, because friendships live inside the chains. If the array were sized to the number of friendships, there could be more people than slots.
For example, 16 people with only 5 friendships would give just 5 slots, so adj_[10] would be out of bounds. capacity_ is the most people the graph can hold, so every vertex is guaranteed a slot. A person with no friends, someone like Toby still has a slot. It just holds nullptr.

## 6. Your network
My network is inspired by the characters from The Office, with a total of 16 people and 16 friendships. There are 3 groups: the main office crew, the outsiders triangle (Andy, Holly, and Karen), and Toby, who is alone in his own group.
Running the three queries: Michael → Stanley is 5 degrees apart, Kelly → Stanley is 7, and Dwight → Toby is not connected. Kevin's friend suggestions were Dwight (1), Pam (1), and Meredith (2 mutual friends, Oscar and Angela). 
Friend groups found 3 groups with sizes 12 / 3 / 1. Stats: 16 people, 16 friendships, and Jim has the most friends with 3.
Two things surprised me. First, Jim has the most friends in the network, but only 3. He is the only link between sales and accounting, so the whole main group depends on him to stay connected. Second, I put Karen in a triangle where everyone knows each other.
That's not 100% true to the show, but it means she gets no suggestions even though she has 2 friends. Suggestions need a friend-of-a-friend you aren't already friends with, and in a triangle there isn't one.