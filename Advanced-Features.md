# Mass apply a Zone
Since adding individual blocks to a zone can be super tedious, you can also assign all blocks in a group to a zone using the following command:

`grouptozone [Block Group Name];[Zone Name]`

For example, I have the zone "deck 1" and have 20 blocks to add to it - instead of having to individually add each block, you can add all the blocks to the group "Deck 1" and run:

`grouptozone Deck 1;deck 1`

Note that due to formatting limitations, you cannot use a semi-colon in the Block Group name.

The same can be done in reverse:

`zonetogroup [Zone Name];[Block Group Name]`

This will create (or updated) the block group with all blocks in the current Zone.

# Mass apply a Function
This is the same concept but for functions:

`grouptofunction [Block Group Name];[Function]`

And the inverse:

`functiontogroup [Function];[Block Group Name]`

Example:

`grouptofunction Deck Lights;warnlight`

Note that this feature won't test if a function is valid for the specified blocks, it will just apply to all blocks in the group.