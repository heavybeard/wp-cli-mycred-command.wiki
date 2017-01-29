[Commands](https://wp-cli.org/commands/) » [mycred](Home) » export

`wp mycred export` - Export Points Log

Quick links: [myCRED_Query_Log](http://codex.mycred.me/classes/mycred_query_log/), [plugin wordpress page](https://it.wordpress.org/plugins/mycred/), [plugin website](https://mycred.me/), [Github issues](https://github.com/heavybeard/wp-cli-mycred-command/issues)

***

## OPTIONS

`<output-file>`
<br>&nbsp;&nbsp;&nbsp;&nbsp;The CSV file name.

`[--user_id=<user_id>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Return the log entries of a specific user.

`[--ctype=<ctype>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Show log entries of a specific cred type. Defaults to `mycred_default`.

`[--number=<number>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Number of entires to return. Defaults to `-1`.

`[--time=<time>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Return log entries according to one of the Time Filters. Available options are:
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`today `– show todays entries
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`yesterday `– show yesterdays entries
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`thisweek `– show this weeks entries
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`thismonth `– show this months entries
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`from,to` – Using Unix timestamps, entries logged between the two timestamps are returned. The two timestamps must be separated with a comma sign and nothing else.

`[--ref=<ref>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Return log entries for a specific hook reference.

`[--ref_id=<ref_id>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Return entires with a specific reference ID.

`[--amount=<amount>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Return entries with a specific amount passed as a integer or float, or a range using an associative array. Required keys are: start (range start), end (range end) or if you want to make a comparison: num (the amount to compare to) and compare (`=`, `LIKE`, `NOT LIKE` etc.).

`[--s=<s>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Return results with this search string. If the user_id is not used here, only the `ref`, `ref_id` and entry columns are searched.

`[--orderby=<orderby>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Oder the results by a given column. Available columns are:
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`id`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blog_id`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ref`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ref_id`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`user_id`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`creds`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ctype`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`entry`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`data`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`time`.
<br>&nbsp;&nbsp;&nbsp;&nbsp;Defaults to `time`.

`[--order=<order>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Choice of ordering the result either Ascending (ASC) or Descending (DESC). Defaults to `DESC`.

`[--ids]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;Choice of only returning the entry ids only (true) or all columns (false). Defaults to all columns (false).

`[--unset=<unset>]`
<br>&nbsp;&nbsp;&nbsp;&nbsp;List of columns (with coma `,`) to remove from results

## EXAMPLES

```bash
# Export all entries
$ wp mycred export filename
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export entries of a specific user
$ wp mycred export filename --user_id=1
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export the last 50 entries
$ wp mycred export filename --number=50
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export todays entries
$ wp mycred export filename --time=today
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export specific users entries from yesterday
$ wp mycred export filename --user_id=1 --time=yesterday
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export entries from imports
$ wp mycred export filename --red=import
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export transfers entries made to a specific user
$ wp mycred export filename --ref=transfer --ref_id=1
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export transfers entries made from one user to another
$ wp mycred export filename --user_id=1 --ref=transfer --ref_id=2
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export entries where 10 points were given
$ wp mycred export filename --amount=10
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export entries where points were between 10 and 20
$ wp mycred export filename --amount="start=10,end=20"
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export entries where points were anything but 20 points were given
$ wp mycred export filename --amount="num=20,compare=!="
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export all entries where the string foo is found
$ wp mycred export filename --s=foo
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export entries ordered by id
$ wp mycred export filename --orderby=id
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export for a given user in ascending order
$ wp mycred export filename --user_id=1 --order=ASC
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv

# Export only the entry ids for e specific user
$ wp mycred export filename --user_id=1 --ids
Success: myCRED log exported here /var/www/wp/wp-content/uploads/mycred/filename.csv
```