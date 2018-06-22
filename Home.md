
    `
    private long internalAddRec(Iterator<Long> itt1, Iterator<Long> itt2, GLinkedList<Long> sum) {
        if(itt1.hasNext() && itt2.hasNext()) {
            long n1 = itt1.next();
            long n2 = itt2.next();
            long carry = internalAddRec(itt1,itt2,sum);
            long s = n1+n2+carry;
            long reminder = s %10;
            carry = s/10;
            sum.insertAtStart(reminder);
            return carry;
        }
        return 0;
    }
`