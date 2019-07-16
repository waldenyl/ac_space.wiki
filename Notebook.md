# July 16, 2019
Eric piloted the 0715 version in experiment room 2. Molly asked a lot of good questions.
### Q: Should the stimuli more evenly distributed in the display?
In the current version of the display, each square is placed in one of the 48 positions on three concentric circles except for the middle line, which seperates the display into the left side and the right side, each containing 24 of these positions. The way each display is generated is by randomly placing the desired number of squares on each side.

`left_pool = grid_rects(grid_rects(:,9)==1,:);`

`right_pool = grid_rects(grid_rects(:,9)==2,:);`

The above code selects all positions of the left side or the right side and putting them into a pool. The next step is to randomly sample from these pools with the number of squares still needed for the distractors (because we have to treat targets differently).

`left_chosen = left_pool(randsample(size(left_pool,1),num_need_left_side_rects), 1:7);`

`right_chosen = right_pool(randsample(size(right_pool,1),num_need_right_side_rects), 1:7);`

This ensures that on each side, each position is equally likely to be chosen as displaying a distractor square; in other words, the squared are not intentionally made to distribute evenly. So, as Molly suspected, the empty spaces showing up frequently in the experiment gives participants a strong sense of one side containing more/less squares than the other side and thus would strongly guide them towards the optimal side, as a result of effort minimization.


The problem then arose when Molly thought 
### Are we going to tell participants that there are two subsets?
This question doesn't seem a big problem to me. 