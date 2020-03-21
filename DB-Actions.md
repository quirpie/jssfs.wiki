DB Actions to create elements in the FileSystem. 

## Create container node
`
{
  "set": [
    {
      "node_name": "Container Name",
      "type": 0
    }
  ]
}
`
## Create file node
`
{ "set":
 [
   { "node_name": "jessy.md",
    "type": 1,
    "content_location": "content/jessy.md"
   }
 ]
}
`

## Query all nodes
`
{
  nodes(func: has(node_name)) {
    node_name
    type
    content_location
  }
}
`
## Create inheritance relationship
`
{
  "set":[
    {
      "uid": "0x2715",
      "inherits": {
        "uid": "0x2716"
      }
    }
  ]
}
`

## Query with inheritance relationships 
`
{
  nodes(func: has(node_name))
  {
    node_name
    type
    content_location
    inherits {
      node_name
    }
  } 
}
`

## Add reference relationship
`
{ "set":[ { "uid": "0x2718", "references": { "uid": "0x2716" } } ] }
`