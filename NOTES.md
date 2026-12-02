# Notes

## Day 1
- sort() cannot sort a list of lists, such as [[count, id], ...].
- sort() does not take a key, so I could not sort IDs by their count.
- Workaround: find the biggest count 3 times and remove that ID each time.
