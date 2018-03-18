here is the log of a d3 blocks metadata update run
this log assumes that:
 1) we don't have any new github usernames to check
 2) we have already updated before, and only need to check since the last update date
    (which in our case was ~20180120.  we'll get everything since 2018-01-19T00:00:00Z 
     to be safe) 

```
➜  blockbuilder-search-index git:(master) ✗ coffee combine-users.coffee
# 205 users from blocks links in SO
# 468 users from blocks links in knight course
# 2594 users added from bb
# 200 added from manual list of users
# 35 users added from blocksplorer
# 3502 users total
```
---
```
➜  blockbuilder-search-index git:(master) ✗ coffee gist-meta.coffee data/new.json '' 'new-users'
# combining 3147 with 25277 existing blocks
# writing 28336 blocks to data/gist-meta.json
# writing 3147 to data/new.json
```
---
```
coffee gist-meta.coffee data/latest-after-20180119.json 2018-01-19T00:00:00Z

# x-ratelimit-remaining: 4752
# done with zuzap, found 1 gists
# done. number of new gists: 84
# combining 84 with 29294 existing blocks
# writing 29327 blocks to data/gist-meta.json
# writing 84 to data/latest-after-20180119.json
```
---
```
# let's clone the gists we just found
coffee gist-cloner.coffee data/latest-after-20180119.json

# looks like that worked
# some sample output
#
# From https://gist.github.com/9893056
#  * branch            master     -> FETCH_HEAD
# Already up-to-date.
# 9893056 zross 0 From https://gist.github.com/9893056
#  * branch            master     -> FETCH_HEAD

# From https://gist.github.com/280cb98c8e49d05181cd
#  * branch            master     -> FETCH_HEAD
# Already up-to-date.
# 280cb98c8e49d05181cd zuzap 0 From https://gist.github.com/280cb98c8e49d05181cd
#  * branch            master     -> FETCH_HEAD

# done writing files
```
---
```
➜  blockbuilder-search-index git:(master) ✗ coffee parse.coffee

# 29325 '6be4e60ab26537300a0f7bf3f050fcf6'
# 29326 'c46227f4e38216113d7635c8b215d3b0'
# 29327 '05261d94df1e95a02a0a5cd1076803f5'
# done
# skipped 0 missing files
# wrote 10445 API blocks
# wrote 11522 Color blocks
# wrote 117120 Files blocks
# wrote 29327 total blocks
```
---
```
➜  blockbuilder-search-index git:(master) ✗ cd data/parsed
➜  parsed git:(master) ✗ pwd
# /Users/m/workspace/blockbuilder-search-index/data/parsed
➜  parsed git:(master) ✗ la
# total 285576
# -rw-r--r--  1 m  staff     2B Mar 16 17:57 apis.json
# -rw-r--r--  1 m  staff   3.2M Mar 16 17:57 blocks-api.json
# -rw-r--r--  1 m  staff   2.2M Mar 16 17:57 blocks-colors-min.json
# -rw-r--r--  1 m  staff   4.2M Mar 16 17:57 blocks-colors.json
# -rw-r--r--  1 m  staff   5.9M Mar 16 17:57 blocks-min.json
# -rw-r--r--  1 m  staff    75M Mar 16 17:57 blocks.json
# -rw-r--r--  1 m  staff     2B Mar 16 17:57 colors.json
# -rw-r--r--  1 m  staff    45M Mar 16 17:57 files-blocks.json
# -rw-r--r--  1 m  staff    10B Mar 16 17:57 libs.csv
# -rw-r--r--  1 m  staff    13B Mar 16 17:57 modules.csv
# -rw-r--r--  1 m  staff   3.6M Aug 14  2017 readme-blocks-graph.json
```

---
```
# now let's update readme-blocks-graph.json
#
# first we copy over the blocks metadata from blockbuilder-search-index
cd readme-vis
cp -r ../blockbuilder-search-index/data/parsed/ data/gist-metadata/input/
cd data/scripts
node 01-gists-with-readme.js
# 21589 README.md files in the d3 gists corpus
#
node 01b-gists-users.js
# wrote 29327 gist ID, github username key, value pairs
# see the results at ../gist-metadata/output/gist-id-to-username.json
#
node 02-gists-with-readme-with-blocks-link.js
# 0 gists with unknown users
# 151 gists with missing files or folders
# 21589 README.md files in the d3 gists corpus
# of those README.md files
# 10815 contain links to bl.ocks.org
#
node 03a-generate-graph.js
# 7911 nodes
# 25769 links
# in the D3 README graph
```