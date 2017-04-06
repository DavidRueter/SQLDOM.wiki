The SQLDOM repository on GitHub was established 4/6/2017.

Prior to that, SourceForge.net was the home of SQLDOM.

Though documentation and files from SourceForge.net have been moved here to GitHub, old versions and old release notes have not been moved to GitHub.

The following is a quick recap of past versions:

**Post-Version .927**
Starting with version .927 there is an alternate flavor of SQLDOM available.

The standard version uses only temporary tables and temporary stored procedures. This is very portable: no changes are made to persistent database objects.

However, there is overhead associated with creation and compilation of the stored procedures.

In a production environment you probably want to have persistent stored procedures.
SQLDOM_core_persist_927.sql does just that: it continues to create temporary tables, but creates persistent stored procedures.

(Temporary tables are desirable both for performance and to prevent conflicts between multiple simultaneous connections.)

When you run SQLDOM_core_persist_927.sql it will create the stored procedures in a schema named "sdom".

You can then call:
`EXEC sdom.spgetInitSession`

This will return the SQL code you need to execute on each new SQL connection to create the temporary tables before using SQLDOM.


**Version .927**
3/21/2013
* Added @HUIDLike as optional parameters for #spgetDOMHTML to allow retrieving a subset of the HTML (where HUID LIKE @HUIDLike + '%').
* Added SET NOCOUNT ON to avoid performance hit if the caller had not set this option.
* The new @HUIDLike parameter is really useful. For example, suppose you want to extract a subset of the HTML--perhaps just a particular DIV. You can find the HUID of the DIV you want by looking at #tblDOMHierarchy (or #spgetDOM), and then simply call:
    `EXEC #spgetDOMHTML @HUIDLike='1.2.1', @PrettyWhitespace=1, @PrintHTML = 1`
* This will return an HTML fragment containing only the DIV and its contents.
* Also, if the caller did not have SET NOCOUNT ON enabled, the SQLDOM routines could run very slowly. This version explicitly sets SET NOCOUNT ON in each procedure to avoid this condition.


**Version .925**
10/10/2012
* Added table #tblDOMHierarchy that is populated by #spgetDOM (to avoid needing to insert results of #spgetDOM into a user-created temp table to utilize the HUID field when joining to DOM rows). NOTE: call #spgetDOM before using #tblDOMHierarchy
* Added procedure #spgetText for convenience in getting text values once #spgetDOM has been called.
* Fixed a problem with parsing script tags that contain text nodes in certain cases due to a bug introduced by optimizations in version .918
* Made improvement to quote detection logic that caused problems with a "/" in attribute values when @Tolerate flag was not set.

**Version .920**
2/23/2012
* Refactor #spgetDOMHTML to fix bugs, streamline
* Note: .919 2/21/2012 had only minor fixes to rendering of comments in #spgetDOMHTML. This was completely replaced by refactored version in .920

**Version .918**
2/20/2012
* Removed dependencies on 3 UDF string helper functions
* Performance increase (approx. 24%: 130ms vs 170ms)
* Clean up some comments
* Note: Performance times are benchmarks for parsing the Google home page--average of 100 iterations.