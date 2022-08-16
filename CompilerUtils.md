# CompilerUtils

`CompilerUtils` is a collection of misc
utility functions used by the AST
compilers. The AST compilers take
the parsed AST to find the comments
and attach them to their respective
artifacts.

An "Artifact" is any given chunk of
code, such as a "ClassDeclaration", a
"FunctionDeclaration", etc...
"Comment Artifacts" are also internally
generated from the comments found in
the source code.

#### <a name="function-collectCommentsIntoArtifacts"></a>function `collectCommentsIntoArtifacts`(`artifacts`: Array&lt;Artifact&gt;): Array&lt;Artifact&gt;
> Collect all comments and assign them to
> their respective artifact. This will iterate
> all artifacts, find comments associated
> with each, and put the associated comments
> into each &quot;artifact.comment&quot; key inside the
> artifact.
> 
> This method will also sort the artifacts by
> source code position, and will also remove
> any duplicate artifacts.
>
> Arguments:
>   * `artifacts`: Array&lt;Artifact&gt;
>      > A list of artifacts and comment artifacts
>      > to mutate.
>
> Return value: Array&lt;Artifact&gt;
>  > Return a new array of artifacts, where the
>  > comment artifacts have been removed, and
>  > inserted into their respective &quot;artifact.comment&quot;.
> 
> <br> 

<br>

#### <a name="function-getGlobalComment"></a>function `getGlobalComment`(`artifacts`: Array&lt;Artifact&gt;): Artifact | undefined
> Search all provided artifacts and find the first global
> comment. If no global comment is found, then return `undefined`.
>
> Arguments:
>   * `artifacts`: Array&lt;Artifact&gt;
>      > A list of artifacts to search.
>
> Return value: Artifact | undefined
>  > Return the global comment artifact specified in
>  > the source file if one exists, `undefined` otherwise.
>
> See also: [isGlobalComment](https:/github.com/th317erd/biblo/wiki/CompilerUtils#function-isGlobalComment)
> 
> <br> 

<br>

#### <a name="function-isGlobalComment"></a>function `isGlobalComment`(`artifacts`: Artifact): boolean
> Check if the specified artifact is a global comment.
> 
> Global comments take the form:
> ```
> ///! This is a global comment.
> ///! There can only be one global comment per-file.
> ///! A global comment is designated by putting an
> ///! exclamation point after the triple forward
> ///! slashes. A global comment will appear at the
> ///! top of the page it specifies via the "DocScope"
> ///! property. All other comments in the same file
> ///! will also inherit any other properties defined
> ///! in a global comment automatically. For example,
> ///! all remaining comments in this file will also
> ///! inherit my "DocScope" property that I specify.
> ///!
> ///! DocScope: MyCustomPageName
> ```
>
> Arguments:
>   * `artifacts`: Artifact
>      > An artifact to check.
>
> Return value: boolean
>  > Return `true` if the specified artifact is
>  > a global comment, or `false` otherwise.
>
> See also: [getGlobalComment](https:/github.com/th317erd/biblo/wiki/CompilerUtils#function-getGlobalComment)
> 
> <br> 

<br>

#### <a name="function-parseDocComment"></a>function `parseDocComment`(`comment`: string, `artifact`: Artifact): Array&lt;Artifact&gt;
> Parse a document comment into its parts.
> This right here is a document comment.
> They are the comments in the code that
> begin with triple forward slash.
> 
> Example return &quot;ParsedComment&quot; object:
> ```javascript
> {
> "description": {
> "type": "Description",
> "body": "Parse a document comment into its parts. This right here is a document comment..."
> },
> "arguments": [
> {
> "type":         "FunctionArgument",
> "name":         "comment",
> "description":  "The document comment to parse.",
> "types":        [ "string" ]
> },
> ...
> ],
> "docScope": "CompilerUtils",
> "return": {
> "type":         "ReturnType",
> "name":         "return",
> "description":  "A parsed document comment object.",
> "types":        [ "ParsedComment" ]
> },
> "properties": [
> {
> "type":         "PropertyDeclaration",
> "name":         "ThePropertyOfAClass",
> "description":  "Some description for this property.",
> "types":        [ "boolean" ]
> }
> ],
> "see": [
> {
> "type":         "SeeAlso",
> "name":         "CompilerUtils.parseDocComments",
> }
> ],
> "types": [ "string", "Array<number>" ],
> ...,
> }
> ```
>
> Arguments:
>   * `comment`: string
>      > The document comment to parse.
>   * `artifact`: Artifact
>      > The artifact that is related to this comment.
>
> Return value: Array&lt;Artifact&gt;
>  > A parsed document comment object.
>
> See also: [parseDocComments](https:/github.com/th317erd/biblo/wiki/CompilerUtils#function-parseDocComments)
> 
> <br> 

<br>

#### <a name="function-parseDocComments"></a>function `parseDocComments`(`artifacts`: Array&lt;Artifact&gt;): Array&lt;Artifact&gt;
> Iterate all artifacts, finding the comment
> artifacts. When a comment artifact is found
> parse it using [parseDocComment](https:/github.com/th317erd/biblo/wiki/CompilerUtils#function-parseDocComment).
> Parsed comments are injected into the related
> artifact under the &quot;comment&quot; key. After all
> comment artifacts have been parsed and stored
> on &quot;comment&quot; keys inside the artifacts, then
> this function returns an array of the original
> artifacts.
>
> Arguments:
>   * `artifacts`: Array&lt;Artifact&gt;
>      > All artifacts to process.
>
> Return value: Array&lt;Artifact&gt;
>  > All artifacts, with their related comments parsed and stored inside them via the &quot;comment&quot; key.
>
> Notes:
>   * This will mutate the incoming &quot;artifacts&quot; by adding a &quot;comment&quot; key to some.
>
> See also: [parseDocComment](https:/github.com/th317erd/biblo/wiki/CompilerUtils#function-parseDocComment)
> 
> <br> 

<br>

#### <a name="function-removeDuplicateArtifacts"></a>function `removeDuplicateArtifacts`(`artifacts`: Array&lt;Artifact&gt;): Array&lt;Artifact&gt;
> Remove duplicate artifacts from the list of artifacts.
> 
> An artifact is considered a duplicate if its &quot;type&quot;,
> &quot;start&quot; position, and &quot;end&quot; position properties are
> the same.
>
> Arguments:
>   * `artifacts`: Array&lt;Artifact&gt;
>      > A list of artifacts and comment artifacts
>      > to process.
>
> Return value: Array&lt;Artifact&gt;
>  > Return a new array of artifacts, where
>  > duplicate artifacts have been removed.
> 
> <br> 

<br>

#### <a name="function-sortArtifacts"></a>function `sortArtifacts`(`artifacts`: Array&lt;Artifact&gt;, `startPositionKey`?: string): Array&lt;Artifact&gt;
> Sort all artifacts by source code position.
>
> Arguments:
>   * `artifacts`: Array&lt;Artifact&gt;
>      > A list of artifacts and comment artifacts
>      > to sort.
>   * `startPositionKey`?: string *(Default: `'start'`)*
>      > An optional key to pull from each artifact to specify
>      > its start position in the code.
>
> Return value: Array&lt;Artifact&gt;
>  > Return a new array of artifacts, where
>  > the artifacts have been sorted based on
>  > their position in the source code.
> 
> <br> 

<br>



