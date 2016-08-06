#!/usr/bin/env python
#
logger.info(trigger)

source_item = sh.return_item(trigger['source'])
prio = trigger['value']
logger.debug("Trigger Item for Priority Logic: {0}, Value: {1}".format(source_item,prio))

has_zwang = False

search_id = source_item.id()+".zwangsstellung"
for child in source_item.return_children():
     if child.id() == search_id:
            has_zwang = True
            
if has_zwang:
    if prio == 0:
        source_item.zwangsstellung([0,0]) 
    elif prio == 1:
        source_item.zwangsstellung([0,1])
    elif prio == 2:
        source_item.zwangsstellung([1,0])
    elif prio == 3:
        source_item.zwangsstellung([1,1])
else:
    logger.debug("Kein Zwangsstellungsitem.")
