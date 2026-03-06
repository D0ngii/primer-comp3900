# Document your edge case here
- To get marks for this section you will need to explain to your tutor:
1) The edge case you identified
Edge case identified: create new student could be passed missing or incorrect values for name, marks, course. 
2) How you have accounted for this in your implementation
To ensure they exist I added a conditional check -> 'if not name or not course or mark is None:'. Mark has a different check of 'is None' as a mark of 0 is still regarded valid. 