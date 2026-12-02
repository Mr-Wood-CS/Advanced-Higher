# Linked Lists

!!! info "What You Need to Know"
    - Describe how nodes and pointers form single and double linked lists.
    - Follow the stored addresses to traverse a list.
    - Identify the pointer values that change when a node is inserted or removed.
    - Compare linked lists with 1-D arrays.

## Single linked list

Each **node** has its own memory address. It stores a data item and a **next pointer**, which holds the address of the next node. **HEAD** holds the address of the first node. The last node's next pointer is **NULL**. An empty list has a NULL head.

![HEAD stores 120. Book at 120 points to Pencil at 450, which points to Paper at 230, which points to Ruler at 610. Ruler's next pointer is NULL.](singly-linked-list.svg)
{: style="text-align: center;" }

Start at HEAD and follow the next pointers. The order is 120 → 450 → 230 → 610 → NULL, so the data is read as Book, Pencil, Paper, Ruler. Each node can occupy a separate location in memory. A single linked list can be followed forwards only.

!!! tip "Finding an item"
    To find Paper, start at HEAD and check Book, then Pencil, then Paper. Reaching NULL means the search has checked every node. To remove Paper, keep track of Pencil as you traverse so you can update its next pointer.

### Insert a node

To insert **Folder** after **Paper**, traverse from HEAD until you reach Paper at address 230.

1. Create Folder at address 555 and set its next pointer to 610, the old value of Paper's next pointer.
2. Set Paper's next pointer to 555. The list now reaches Ruler through the new node.

![Before insertion, Paper points to Ruler at 610. After insertion, Paper points to Folder at 555 and Folder points to Ruler at 610.](singly-linked-list-insert.svg)
{: style="text-align: center;" }

### Remove a node

Starting from the original list, remove **Pencil** at address 450. Find its predecessor by following the list from HEAD. Here, **Book** is already the first node. Set Book's next pointer to 230, the value in Pencil's next pointer. The list now skips Pencil, and the removed node's memory can be released.

![Before removal, Book points to Pencil at 450. After removal, Book points directly to Paper at 230.](singly-linked-list-delete.svg)
{: style="text-align: center;" }

## Double linked list

Each node also stores a **previous pointer**. The first node's previous pointer is NULL and the last node's next pointer is NULL. Starting at Ruler, the previous pointers lead through Paper, Pencil and Book.

!!! tip "What the extra pointer gives you"
    If you already have Paper's address, its previous pointer takes you straight to Pencil. This lets you insert before Paper or remove Paper without searching from HEAD for its predecessor. You can also insert directly after a known node. To insert at the front, use HEAD. To append without traversal, you need the last node's address, for example from a stored tail pointer. Each previous pointer takes extra memory.

![HEAD stores 120. In forward order, Book at 120 links to Pencil at 450, Paper at 230 and Ruler at 610. The previous pointers give the reverse order. Book has previous NULL and Ruler has next NULL.](doubly-linked-list.svg)
{: style="text-align: center;" }

### Insert a node

Insert **Folder** at address 555 after **Paper** at address 230. Paper's next pointer gives the address of **Ruler**, 610.

1. Set Folder's previous pointer to 230 and its next pointer to 610.
2. Set Paper's next pointer to 555 and Ruler's previous pointer to 555.

![Folder is inserted between Paper and Ruler. Folder stores previous 230 and next 610. Paper's next pointer and Ruler's previous pointer both change to 555.](doubly-linked-list-insert.svg)
{: style="text-align: center;" }

### Remove a node

Starting from the original list, remove **Pencil** at address 450. Its previous pointer gives **Book** at 120, and its next pointer gives **Paper** at 230. Set Book's next pointer to 230 and Paper's previous pointer to 120. The removed node's memory can then be released.

![After removing Pencil, Book's next pointer is 230 and Paper's previous pointer is 120.](doubly-linked-list-delete.svg)
{: style="text-align: center;" }

When removing the first node, update HEAD to the address of its successor, or to NULL if the list becomes empty. In a double linked list, also set the new first node's previous pointer to NULL if there is a successor.

## Comparing linked lists and 1-D arrays

A linked list grows and shrinks as nodes are added and removed. A typical 1-D array has a declared size and offers direct access by index. To reach a position in a linked list from HEAD, follow the pointers through the preceding nodes.

Once the neighbours are known, insertion and removal change pointers while the other nodes keep their addresses. In an ordered 1-D array, inserting or removing an item can require shifting later elements. The work of locating a node is separate from the work of changing its links.

A node's data field can hold different kinds of values if its definition allows it. For example, a list could store both text and numbers. A typical typed 1-D array declares one element type.

[Qualifications Scotland course specification, Appendix 7](https://www.sqa.org.uk/sqa/files_ccc/ah-course-spec-computing-science.pdf#page=91)
