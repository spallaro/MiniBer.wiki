Some protocols put a whole encoding inside an OCTET STRING: X.509 extensions do (`extnValue`). The decoder doesn't look into primitive values, because their contents are not always TLVs. `TryParseSubNodes` tries, and gives the nodes it finds:

```csharp
Node extnValue = Decoder.Decode([0x04, 0x05, 0x30, 0x03, 0x02, 0x01, 0x07])[0]; // OCTET STRING { SEQUENCE { 7 } }

bool parsed = extnValue.TryParseSubNodes(out Nodes? inner); // true: inner holds the SEQUENCE
int value = inner![0].Nodes![0].ReadInt32();                // 7
```

It returns `false`, with `null` nodes, when the contents are not valid TLVs; nothing is logged. The node itself is not changed: `extnValue.Nodes` is still `null`. The contents are read where they are, in the data the node already refers to, without copying them. `TryParseSubNodes(options, out nodes)` takes the same `DecodeOptions` as `Decode`.

To change the inner value, build the OCTET STRING again from the changed nodes:

```csharp
Node changed = extnValue.WithContents(Encoder.Encode(inner[0].WithNodes(Node.Integer(8))));
// 04 05 30 03 02 01 08
```
