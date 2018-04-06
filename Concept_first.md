### Stride with MLFQ(designed by KookHoi)
1. **MLFQ** has 3-level feedback queue.
2. We devide the proportion on the basis of 100 tics, which is the criteria of boost.
 + We will think **100 tics a loop.**
3. To promise the proportion of CPU share, we give tics to process as many as the percentage they require.
 + If process A requires `10%`, we give `10 tics` to it.
 + To promise the share for MLFQ, total share of processes cannot exceed 80%, that is 80tics. If process require exceeding share, we do not run this process.
4. Every process **get slept** when they exhaust their tics given.
 + Running mechanism is MLFQ. In first queue, it runs 5tics, then drop its priority.
 + When he runs 10 tics in one loop, it goes to sleep.
 + The process will **wake up when boosting, the loop ends.**
 + We can promise the proportion in every loop by this way.
5. To promise the stride in small case, we change the sequence of RR.
 + Originally, we do RR when several processes exist in the same queue, and RR happens fairly by the tics in description.
   + For example, A requires 15% and  B 50%, and get in the queue at the same time. Share of 50/15 is 3. So we run B three times more.
   + It means that A runs one time by the tic of RR, then B runs three times.
   + We can promise the proportion in more transient time.
   + It adjust every queue, the ratio between processes calculate newly when the running queue is changed.
6. Rest things are same with description.

