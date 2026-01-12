# Dependency Migration Guide

This guide helps you migrate from the old requirements.txt to the updated, secure version.

## Quick Start

```bash
# 1. Backup current environment (optional)
pip freeze > requirements-backup.txt

# 2. Uninstall old dependencies
pip uninstall -y psycopg2-binary PyMySQL aiofiles ecdsa python-jose

# 3. Install updated dependencies
pip install -r requirements-updated.txt

# 4. Verify installation
pip-audit
pytest
```

## Detailed Changes

### 1. Security Fix: python-jose

**Before:**
```python
python-jose
```

**After:**
```python
python-jose[cryptography]==3.5.0
```

**Why:** The base `python-jose` uses `ecdsa` library which has CVE-2024-23342. The `[cryptography]` extra uses the more secure `cryptography` library instead.

**Code Changes:** None required - API remains the same.

**Testing:**
```bash
# Verify JWT encoding/decoding still works
pytest Project\ 5/TodoApp/test/test_auth.py -v
```

---

### 2. Updated Packages

**Before:**
```python
bcrypt==4.0.1
cryptography
```

**After:**
```python
bcrypt==5.0.0
cryptography==46.0.3
```

**Why:** Security patches and bug fixes.

**Code Changes:** None required - backward compatible.

**Testing:**
```bash
# Verify password hashing still works
pytest Project\ 5/TodoApp/test/ -k "password" -v
```

---

### 3. Removed: Database Drivers

**Removed:**
```python
psycopg2-binary  # PostgreSQL driver
PyMySQL          # MySQL driver
```

**Why:** Project uses SQLite exclusively. These add ~5MB of unnecessary binary dependencies.

**Impact:** None - these were never imported in the code.

**If you need them later:**
```bash
# PostgreSQL
pip install psycopg2-binary==2.9.11

# MySQL
pip install PyMySQL==1.1.2
```

---

### 4. Removed: aiofiles

**Removed:**
```python
aiofiles
```

**Why:** No async file operations found in codebase.

**Impact:** None - never imported.

**If you need it later:**
```bash
pip install aiofiles==25.1.0
```

---

## Verification Checklist

After migration, verify everything works:

- [ ] Install updated dependencies: `pip install -r requirements-updated.txt`
- [ ] Run security audit: `pip-audit` (should show 0 vulnerabilities)
- [ ] Run all tests: `pytest Project\ 5/TodoApp/test/ -v`
- [ ] Test authentication: Login/logout functionality
- [ ] Test password change: User password update
- [ ] Start server: `uvicorn main:app --reload` (from Project 5/TodoApp)
- [ ] Manual testing: Create/read/update/delete todos

## Troubleshooting

### Issue: "No module named 'ecdsa'"

**Cause:** Some cached packages may still reference ecdsa.

**Fix:**
```bash
pip uninstall -y ecdsa python-jose
pip install python-jose[cryptography]==3.5.0
```

---

### Issue: "ImportError: cannot import name 'jwt' from 'jose'"

**Cause:** python-jose not installed correctly.

**Fix:**
```bash
pip install --force-reinstall python-jose[cryptography]==3.5.0
```

---

### Issue: Tests failing after bcrypt update

**Cause:** Unlikely, but bcrypt 5.0.0 has some internal changes.

**Fix:**
```bash
# Check if passlib needs update
pip install --upgrade passlib

# If issue persists, rollback:
pip install bcrypt==4.0.1
```

---

### Issue: "No module named 'psycopg2'"

**Cause:** If you actually need PostgreSQL support.

**Fix:**
```bash
# Add back PostgreSQL support
pip install psycopg2-binary==2.9.11

# Update database.py connection string:
SQLALCHEMY_DATABASE_URL = 'postgresql://user:pass@localhost/dbname'
```

---

## Production Deployment

### Docker

Update your `Dockerfile`:

```dockerfile
# Old
COPY requirements.txt .
RUN pip install -r requirements.txt

# New
COPY requirements-updated.txt requirements.txt
RUN pip install -r requirements.txt
```

### Continuous Integration

Update your `.github/workflows/test.yml` or similar:

```yaml
- name: Install dependencies
  run: |
    pip install -r requirements-updated.txt
    pip install pip-audit

- name: Security audit
  run: pip-audit

- name: Run tests
  run: pytest
```

---

## Rollback Plan

If you need to rollback:

```bash
# Restore original dependencies
pip install -r requirements.txt

# Note: Security vulnerabilities will return
```

---

## Next Steps

1. **Update requirements.txt:**
   ```bash
   cp requirements-updated.txt requirements.txt
   ```

2. **Commit changes:**
   ```bash
   git add requirements.txt DEPENDENCY_AUDIT_REPORT.md
   git commit -m "Security: Update dependencies, fix CVE-2024-23342, remove unused packages"
   ```

3. **Update documentation:**
   - Update README.md with new installation instructions
   - Document any environment variables needed

4. **Set up automated security scanning:**
   - Add `pip-audit` to CI/CD pipeline
   - Consider using Dependabot or Snyk

5. **Security improvements:**
   - Move SECRET_KEY to environment variables
   - Add `.env.example` file
   - Use `python-dotenv` for local development

---

## Questions?

If you encounter issues not covered here:

1. Check the full audit report: `DEPENDENCY_AUDIT_REPORT.md`
2. Verify Python version compatibility (3.11+)
3. Clear pip cache: `pip cache purge`
4. Try in a fresh virtual environment
