```
➜  blockbuilder-search-index git:(master) ✗ coffee combine-users.coffee
205 users from blocks links in SO
468 users from blocks links in knight course
2594 users added from bb
200 added from manual list of users
35 users added from blocksplorer
3502 users total
```
---
```
➜  blockbuilder-search-index git:(master) ✗ coffee gist-meta.coffee data/new.json '' 'new-users'
combining 3147 with 25277 existing blocks
writing 28336 blocks to data/gist-meta.json
writing 3147 to data/new.json
```
---

coffee gist-meta.coffee data/latest.json 2017-09-14T00:00:00Z

x-ratelimit-remaining: 0
done with tnightingale, found 0 gists
x-ratelimit-remaining: 0
done with tomcardoso, found 0 gists

done. number of new gists: 2827
combining 2827 with 28336 existing blocks
writing 29191 blocks to data/gist-meta.json
writing 2827 to data/latest.json

```
# run this again in one hour
# when the github API rate-limit resets
# trim usables.csv to only contain users `tnightingale` and later
# that's 208 remaining users to check for new blocks
```

---
```
# with trimmed usables.csv
coffee gist-meta.coffee data/latest-2.json 2017-09-14T00:00:00Z

combining 250 with 29191 existing blocks
writing 29294 blocks to data/gist-meta.json
writing 250 to data/latest-2.json
```
---
```
# let's clone the gists we just found
coffee gist-cloner.coffee data/new.json
coffee gist-cloner.coffee data/latest.json
coffee gist-cloner.coffee data/latest-2.json
```
---
```
➜  blockbuilder-search-index git:(master) ✗ coffee parse.coffee
...
29293 '715809c31b4fff02268818704f84eb55'
29294 'd863e83b41e94ad6aa6dc36077d3cff4'
done
skipped 0 missing files
wrote 10445 API blocks
wrote 11522 Color blocks
wrote 117005 Files blocks
wrote 29294 total blocks
```
---
```
➜  parsed git:(master) ✗ pwd
/Users/m/workspace/blockbuilder-search-index/data/parsed
➜  parsed git:(master) ✗ la
total 285312
-rw-r--r--  1 m  staff     2B Jan 23 08:57 apis.json
-rw-r--r--  1 m  staff   3.2M Jan 23 08:57 blocks-api.json
-rw-r--r--  1 m  staff   2.2M Jan 23 08:57 blocks-colors-min.json
-rw-r--r--  1 m  staff   4.2M Jan 23 08:57 blocks-colors.json
-rw-r--r--  1 m  staff   5.9M Jan 23 08:57 blocks-min.json
-rw-r--r--  1 m  staff    75M Jan 23 08:57 blocks.json
-rw-r--r--  1 m  staff     2B Jan 23 08:57 colors.json
-rw-r--r--  1 m  staff    45M Jan 23 08:57 files-blocks.json
-rw-r--r--  1 m  staff    10B Jan 23 08:57 libs.csv
-rw-r--r--  1 m  staff    13B Jan 23 08:57 modules.csv
-rw-r--r--  1 m  staff   3.6M Aug 14 14:04 readme-blocks-graph.json
➜  parsed git:(master) ✗

---

➜  parsed git:(master) ✗ cp -r /Users/m/workspace/blockbuilder-search-index/data/parsed/ /Users/m/workspace/readme-vis/data/gist-metadata/input/

--- 

➜  scripts git:(master) ✗ pwd
/Users/m/workspace/readme-vis/data/scripts
➜  scripts git:(master) ✗ node 01-gists-with-readme.js
21565 README.md files in the d3 gists corpus
null
```
---
```
➜  scripts git:(master) ✗ node 01b-gists-users.js
wrote 29294 gist ID, github username key, value pairs
see the results at ../gist-metadata/output/gist-id-to-username.json
null
```
---
```
➜  scripts git:(master) ✗ node 02-gists-with-readme-with-blocks-link.js
0 gists with unknown users
151 gists with missing files or folders
21565 README.md files in the d3 gists corpus
of those README.md files
10801 contain links to bl.ocks.org
null
null
null
```
---
```
➜  scripts git:(master) ✗ node 03a-generate-graph.js
7902 nodes
25747 links
in the D3 README graph
null
```
---
```
➜  parsed git:(master) ✗ pwd
/Users/m/workspace/blockbuilder-search-index/data/parsed
➜  parsed git:(master) ✗ cp {blocks-api.json,blocks-colors.json,blocks-min.json} /Users/m/workspace/blockbuilder-graph-search-index/data/source-data/
```
---
```
➜  output git:(master) ✗ pwd
/Users/m/workspace/readme-vis/data/gist-metadata/output
➜  output git:(master) ✗ cp readme-blocks-graph.json /Users/m/workspace/blockbuilder-graph-search-index/data/source-data/
```
---
```
# fix multiple line entries in csv
# data/csv-graphs-for-neo4j/readme-links-blocks.csv, position:28391, line:344]
```

---
```
# Detected field which spanned multiple lines for an import where --multiline-fields=false. If you know that your input data include fields containing new-line characters then import with this option set to true.
# Caused by:ERROR in input
#  data source: BufferedCharSeeker[source:/home/ubuntu/workspace/blockbuilder-graph-search-index/data/csv-graphs-for-neo4j/readme-links-blocks.csv, position:520242, line:5724]
```


---
```
# org.neo4j.unsafe.impl.batchimport.cache.idmapping.string.DuplicateInputIdException: Id '4063663' is defined more than once in global id space, at least at /home/ubuntu/workspace/blockbuilder-graph-search-index/data/csv-graphs-for-neo4j/readme-links-blocks.csv:659 and /home/ubuntu/workspace/blockbuilder-graph-search-index/data/csv-graphs-for-neo4j/readme-links-blocks.csv:1744
```
---
```
# org.neo4j.unsafe.impl.batchimport.cache.idmapping.string.DuplicateInputIdException: Id '5671250' is defined more than once in global id space, at least at /home/ubuntu/workspace/blockbuilder-graph-search-index/data/csv-graphs-for-neo4j/readme-links-blocks.csv:218 and /home/ubuntu/workspace/blockbuilder-graph-search-index/data/csv-graphs-for-neo4j/readme-links-blocks.csv:7421
```

---
```
# search for regexes
# \n",
# ,",
# to find more examples of these bad pattern

# find `\n"`,
# replace `",`
```

---
```
➜  blockbuilder-graph-search-index git:(master) sudo neo4j-import --into /var/lib/neo4j/data/databases/graph.db/ --nodes /home/ubuntu/workspace/blockbuilder-graph-search-index/data/csv-graphs-for-neo4j/readme-links-blocks.csv --relationships /home/ubuntu/workspace/blockbuilder-graph-search-index/data/csv-graphs-for-neo4j/readme-links-relationships.csv


IMPORT DONE in 3s 183ms.
Imported:
  7896 nodes
  10548 relationships
  39417 properties
Peak memory usage: 516.31 MB
There were bad entries which were skipped and logged into /var/lib/neo4j/data/databases/graph.db/bad.log
```








