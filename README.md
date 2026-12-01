# tpm2

TPM 2.0 commands for Foundation programs, spoken directly on `/dev/tpmrm0` or to a software TPM,
with no TSS library underneath.

| Name | Does |
| --- | --- |
| `OpenConfigured` | open a TPM from a TCTI string: `device:<path>`, `swtpm:host=...,port=...` or `mssim:...` |
| `OpenDevice`, `OpenSimulator` | open a character device or the command port of a software TPM |
| `NewTPM` | wrap a transport in the command set below |
| `TPM.CreatePrimary`, `Create`, `Load`, `FlushContext`, `EvictControl`, `ReadPublic` | objects and their handles |
| `TPM.Unseal`, `UnsealWithPolicy` | open a sealed object with its authorization value or a policy session |
| `TPM.StartPolicy`, `PolicyAuthValue`, `PolicyPCR`, `PolicyGetDigest` | policy sessions, real or trial |
| `TPM.SignDigest` | sign a digest with an ECDSA P-256 key |
| `TPM.NVDefineSpace`, `NVWrite`, `NVRead`, `NVIncrement`, `NVReadPublic` | NV indices and counters |
| `TPM.Properties` | read capability properties, with `PropertyOf` to pick one |
| `StorageTemplate`, `SealTemplate`, `SigningTemplate`, `PCRSelection` | the TCG templates and a SHA-256 PCR selection |
| `IsLockout`, `IsAuthFailure`, `DescribeCode`, `Describe` | read response codes and errors |

Password and policy sessions carry HMAC authorization.

## Use

```
dependency tpm2 ^0.1.0 registry foundation
```

```foundation
import std.bytes
import tpm2

fn unsealed(
    private bytes.Bytes,
    public bytes.Bytes,
    pin bytes.Bytes
) Result<own bytes.Bytes, tpm2.Error> {
    const transport = tpm2.OpenConfigured("device:/dev/tpmrm0") else problem {
        return .Err(problem)
    }
    var chip = tpm2.NewTPM($transport)
    const template = tpm2.StorageTemplate() else problem {
        return .Err(problem)
    }
    const parent = chip.CreatePrimary(tpm2.Owner(), template) else problem {
        return .Err(problem)
    }
    const loaded = chip.Load(parent, private, public) else problem {
        return .Err(problem)
    }
    chip.Unseal(loaded.Handle, pin)
}
```

## Tests

The sealing test runs against `swtpm` when it is installed and is skipped otherwise.

```sh
foundationc package resolve .
foundationc test .
```

## License

MIT OR Apache-2.0.
