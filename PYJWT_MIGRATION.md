# Migration from python-jose to PyJWT

## Why Migrate?

**CRITICAL:** `python-jose` has been **abandoned since 2021** and depends on `ecdsa` which has **CVE-2024-23342** (CVSS 7.4 - High).

### Key Points:
- ❌ **No patch available** - The ecdsa maintainers consider side-channel attacks out of scope
- ❌ **python-jose[cryptography] doesn't help** - Still requires vulnerable ecdsa package
- ✅ **PyJWT is the recommended alternative** - Actively maintained, used by FastAPI team
- ✅ **Nearly identical API** - Minimal code changes required

## Quick Migration

### 1. Update Dependencies

**requirements.txt - BEFORE:**
```python
python-jose==3.5.0
```

**requirements.txt - AFTER:**
```python
pyjwt[crypto]==2.10.1
cryptography==46.0.3  # Required by pyjwt[crypto]
```

### 2. Update Import Statements

**BEFORE:**
```python
from jose import jwt, JWTError
```

**AFTER:**
```python
import jwt
from jwt.exceptions import InvalidTokenError as JWTError  # Alias for compatibility
```

### 3. Update JWT Encoding (No Changes Needed!)

The `jwt.encode()` function works identically:

```python
# This code works with both python-jose AND PyJWT!
token = jwt.encode(
    {'sub': username, 'id': user_id, 'role': role},
    SECRET_KEY,
    algorithm=ALGORITHM
)
```

**Note:** PyJWT 2.0+ returns a string directly (not bytes), which is what we want.

### 4. Update JWT Decoding (Minor Change)

**BEFORE (python-jose):**
```python
payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
```

**AFTER (PyJWT):**
```python
# Same syntax! Just use options parameter for test cases
payload = jwt.decode(
    token,
    SECRET_KEY,
    algorithms=[ALGORITHM],
    options={'verify_signature': True}  # True is default
)
```

For tests that skip signature verification:
```python
# Test code that verifies token structure only
payload = jwt.decode(
    token,
    SECRET_KEY,
    algorithms=[ALGORITHM],
    options={'verify_signature': False}
)
```

## Complete Code Changes

### File: `Project 5/TodoApp/routers/auth.py`

**Lines 11-12 - BEFORE:**
```python
from jose import jwt, JWTError
```

**Lines 11-12 - AFTER:**
```python
import jwt
from jwt.exceptions import InvalidTokenError as JWTError
```

That's it! All `jwt.encode()` and `jwt.decode()` calls remain unchanged.

---

### File: `Project 5/TodoApp/test/test_auth.py`

**Line 3 - BEFORE:**
```python
from jose import jwt
```

**Line 3 - AFTER:**
```python
import jwt
```

**Line 32-33 - BEFORE:**
```python
decoded_token = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM],
                           options={'verify_signature': False})
```

**Line 32-33 - AFTER:**
```python
# Same code - no changes needed!
decoded_token = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM],
                           options={'verify_signature': False})
```

---

### Apply to All Projects

The same changes apply to:
- `Project 3/TodoApp/routers/auth.py`
- `Project 3.5/TodoApp/routers/auth.py`
- `Project 4/TodoApp/routers/auth.py`
- `Project 4/TodoApp/test/test_auth.py`

## Installation & Verification

```bash
# 1. Uninstall old packages
pip uninstall -y python-jose ecdsa rsa pyasn1

# 2. Install PyJWT
pip install "pyjwt[crypto]==2.10.1" "cryptography==46.0.3"

# 3. Verify no vulnerabilities
pip-audit  # Should show 0 vulnerabilities!

# 4. Run tests
pytest Project\ 5/TodoApp/test/test_auth.py -v

# 5. Test all projects
for project in "Project 3" "Project 3.5" "Project 4" "Project 5"; do
    echo "Testing $project..."
    pytest "$project/TodoApp/test/" -v
done
```

## API Differences Summary

| Operation | python-jose | PyJWT | Notes |
|-----------|-------------|-------|-------|
| Encode | `jwt.encode(payload, key, algorithm='HS256')` | Same | ✅ Identical |
| Decode | `jwt.decode(token, key, algorithms=['HS256'])` | Same | ✅ Identical |
| Exception | `jose.JWTError` | `jwt.InvalidTokenError` | Use alias |
| Return type | String (3.5.0+) | String | ✅ Same |
| Options | `options={'verify_signature': False}` | Same | ✅ Same |

## Benefits of PyJWT

1. **Security**: No vulnerable dependencies
2. **Maintenance**: Actively maintained (latest: 2.10.1, Jan 2025)
3. **Performance**: Faster than python-jose
4. **Compatibility**: Used by FastAPI, Flask-JWT-Extended, etc.
5. **Community**: 4.9k+ GitHub stars, 17M+ monthly downloads

## Testing Checklist

After migration:

- [ ] JWT encoding creates valid tokens
- [ ] JWT decoding validates tokens correctly
- [ ] Authentication login returns tokens
- [ ] Protected routes validate tokens
- [ ] Token expiration works
- [ ] Invalid tokens are rejected
- [ ] All unit tests pass
- [ ] `pip-audit` shows 0 vulnerabilities

## Rollback (If Needed)

```bash
pip uninstall -y pyjwt
pip install python-jose==3.5.0

# Revert import changes in code
# Note: Security vulnerability returns!
```

## Additional Resources

- PyJWT Documentation: https://pyjwt.readthedocs.io/
- FastAPI Discussion on python-jose: https://github.com/fastapi/fastapi/discussions/9587
- CVE-2024-23342 Details: https://nvd.nist.gov/vuln/detail/cve-2024-23342

---

**Sources:**
- [FastAPI Discussion #9587: Why python-jose is still recommended when nearly abandoned](https://github.com/fastapi/fastapi/discussions/9587)
- [CVE-2024-23342 - National Vulnerability Database](https://nvd.nist.gov/vuln/detail/cve-2024-23342)
- [Wazuh Issue #21662: Investigate PyJWT to replace python-jose](https://github.com/wazuh/wazuh/issues/21662)
- [python-jose Security Vulnerabilities - Snyk](https://security.snyk.io/package/pip/python-jose)
