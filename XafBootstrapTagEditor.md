# How it looks
![XafBootstrapTagEditor](http://i61.tinypic.com/14vim93.png)

# How it works

You must specify two property attributes: EditorAlias and TagSource.

Sample:
<pre>
[EditorAlias("XafBootstrapTagEditor")]
[TagSource(typeof(SecuritySystemUser))]
public String UserTags
{  
   get; 
   set; 
}
</pre>

TagSource can handle classes, enums and strings ('key|value'). You can use several tag sources to build multi-selection list from several sources.