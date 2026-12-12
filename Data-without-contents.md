Some formats list tags and lengths without the values, e.g. EMV data object lists (DOL): `9F02 06` means "6 bytes of Amount, Authorised". `DecodeOptions.NoData` reads them:

```csharp
Nodes dol = Decoder.Decode([0x9F, 0x02, 0x06, 0x9F, 0x1A, 0x02, 0x95, 0x05], DecodeOptions.NoData);
// 9F 02, Length 6 / 9F 1A, Length 2 / 95, Length 5; Contents are empty

byte[] again = Encoder.Encode(dol, EncodingRules.Ber); // 9F 02 06 9F 1A 02 95 05
```

The encoder writes such nodes back as tags and declared lengths only.
