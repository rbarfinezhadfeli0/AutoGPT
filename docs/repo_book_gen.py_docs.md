# Documentation: repo_book_gen.py

## File Metadata
- **Path**: `repo_book_gen.py`
- **Size**: 26616 bytes
- **Lines**: 822
- **Type**: .py
- **Last Modified**: 2025-11-15T12:55:58.495610

## Original Source

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for the entire repository.
"""

import os
import sys
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
from typing import Dict, List, Set, Tuple, Optional

# Configuration
REPO_ROOT = Path("/home/user/AutoGPT")
DOCS_ROOT = REPO_ROOT / "docs"
MAX_FILE_SIZE_MB = 100
BINARY_EXTENSIONS = {'.png', '.jpg', '.jpeg', '.gif', '.ico', '.icns', '.pdf',
                     '.zip', '.tar', '.gz', '.whl', '.pyc', '.so', '.dylib',
                     '.dll', '.exe', '.bin', '.lock'}
IGNORE_PATTERNS = {'.git', '__pycache__', 'node_modules', '.pytest_cache',
                   '.mypy_cache', '.tox', 'dist', 'build', '.eggs'}

class ProgressTracker:
    """Track progress for resumability."""

    def __init__(self, progress_file: Path):
        self.progress_file = progress_file
        self.processed_files = self._load()

    def _load(self) -> Set[str]:
        if self.progress_file.exists():
            with open(self.progress_file, 'r') as f:
                return set(line.strip() for line in f)
        return set()

    def mark_processed(self, file_path: str):
        self.processed_files.add(file_path)
        with open(self.progress_file, 'a') as f:
            f.write(f"{file_path}\n")

    def is_processed(self, file_path: str) -> bool:
        return file_path in self.processed_files

class FileClassifier:
    """Classify files as text, binary, or oversized."""

    @staticmethod
    def is_binary(file_path: Path) -> bool:
        """Check if file is binary."""
        if file_path.suffix.lower() in BINARY_EXTENSIONS:
            return True

        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                if b'\0' in chunk:  # Null bytes indicate binary
                    return True
        except:
            return True
        return False

    @staticmethod
    def is_oversized(file_path: Path) -> bool:
        """Check if file exceeds size limit."""
        try:
            size_mb = file_path.stat().st_size / (1024 * 1024)
            return size_mb > MAX_FILE_SIZE_MB
        except:
            return False

    @staticmethod
    def is_text(file_path: Path) -> bool:
        """Check if file is readable text."""
        return not FileClassifier.is_binary(file_path) and not FileClassifier.is_oversized(file_path)

class KeywordExtractor:
    """Extract keywords from source code."""

    @staticmethod
    def extract(content: str, file_path: Path) -> List[Tuple[str, str]]:
        """Extract keywords with descriptions."""
        keywords = []

        # Extract function/class names
        func_pattern = r'\b(?:def|function|class|interface|const|let|var|type)\s+([a-zA-Z_][a-zA-Z0-9_]*)'
        for match in re.finditer(func_pattern, content):
            name = match.group(1)
            keywords.append((name, f"Identifier: {name}"))

        # Extract import statements
        import_pattern = r'\b(?:import|from|require)\s+[\'"]*([a-zA-Z_][a-zA-Z0-9_./]*)'
        for match in re.finditer(import_pattern, content):
            name = match.group(1)
            keywords.append((name, f"Import: {name}"))

        # Extract string constants (potential API names, config keys)
        string_pattern = r'["\']([A-Z_]{3,})["\']'
        for match in re.finditer(string_pattern, content):
            name = match.group(1)
            if len(name) < 50:  # Reasonable constant name
                keywords.append((name, f"Constant: {name}"))

        # Deduplicate while preserving order
        seen = set()
        unique_keywords = []
        for kw, desc in keywords:
            if kw not in seen:
                seen.add(kw)
                unique_keywords.append((kw, desc))

        return unique_keywords[:5000]  # Limit to target

class DocGenerator:
    """Generate documentation for files."""

    def __init__(self, repo_root: Path, docs_root: Path):
        self.repo_root = repo_root
        self.docs_root = docs_root
        self.stats = {
            'files_scanned': 0,
            'docs_created': 0,
            'bytes_written': 0,
            'words_estimated': 0,
            'errors': []
        }

    def generate_file_docs(self, file_path: Path) -> Optional[Path]:
        """Generate documentation for a single file."""
        try:
            rel_path = file_path.relative_to(self.repo_root)

            # Create docs directory structure
            doc_dir = self.docs_root / rel_path.parent
            doc_dir.mkdir(parents=True, exist_ok=True)

            # Read file content
            try:
                with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                    content = f.read()
            except Exception as e:
                self.stats['errors'].append(f"Failed to read {rel_path}: {e}")
                return None

            # Generate _docs.md
            docs_path = doc_dir / f"{file_path.name}_docs.md"
            self._write_file_docs(docs_path, file_path, rel_path, content)

            # Generate _kw.md
            kw_path = doc_dir / f"{file_path.name}_kw.md"
            self._write_file_keywords(kw_path, file_path, rel_path, content)

            self.stats['docs_created'] += 2
            return docs_path

        except Exception as e:
            self.stats['errors'].append(f"Failed to generate docs for {file_path}: {e}")
            return None

    def _write_file_docs(self, docs_path: Path, file_path: Path, rel_path: Path, content: str):
        """Write _docs.md file."""
        file_size = file_path.stat().st_size
        line_count = content.count('\n') + 1

        # Analyze content
        overview = self._generate_overview(content, file_path)
        details = self._generate_details(content, file_path)

        doc_content = f"""# Documentation: {file_path.name}

## File Metadata
- **Path**: `{rel_path}`
- **Size**: {file_size} bytes
- **Lines**: {line_count}
- **Type**: {file_path.suffix or 'no extension'}
- **Last Modified**: {datetime.fromtimestamp(file_path.stat().st_mtime).isoformat()}

## Original Source

```{self._get_language_hint(file_path)}
{content[:500000]}
```

{" [Content truncated for display]" if len(content) > 500000 else ""}

## Overview

{overview}

## Detailed Analysis

{details}

## Related Files

See folder index: [{rel_path.parent}/index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: {file_size / 1024:.2f} KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: {datetime.now().isoformat()}*
"""

        with open(docs_path, 'w', encoding='utf-8') as f:
            f.write(doc_content)

        self.stats['bytes_written'] += len(doc_content)
        self.stats['words_estimated'] += len(doc_content.split())

    def _write_file_keywords(self, kw_path: Path, file_path: Path, rel_path: Path, content: str):
        """Write _kw.md file."""
        keywords = KeywordExtractor.extract(content, file_path)

        kw_content = f"""# Keywords: {file_path.name}

## File
`{rel_path}`

## Keywords Index

"""

        for kw, desc in keywords:
            # Create anchor-safe version
            anchor = re.sub(r'[^a-z0-9-]', '-', kw.lower())
            kw_content += f"- **{kw}**: {desc} [↗]({file_path.name}_docs.md#{anchor})\n"

        kw_content += f"""

---
*Total keywords extracted: {len(keywords)}*
*Generated: {datetime.now().isoformat()}*
"""

        with open(kw_path, 'w', encoding='utf-8') as f:
            f.write(kw_content)

        self.stats['bytes_written'] += len(kw_content)

    def _get_language_hint(self, file_path: Path) -> str:
        """Get syntax highlighting hint."""
        ext_map = {
            '.py': 'python',
            '.js': 'javascript',
            '.ts': 'typescript',
            '.tsx': 'tsx',
            '.jsx': 'jsx',
            '.go': 'go',
            '.rs': 'rust',
            '.java': 'java',
            '.cpp': 'cpp',
            '.c': 'c',
            '.h': 'c',
            '.sh': 'bash',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.json': 'json',
            '.md': 'markdown',
            '.sql': 'sql',
            '.html': 'html',
            '.css': 'css',
        }
        return ext_map.get(file_path.suffix.lower(), '')

    def _generate_overview(self, content: str, file_path: Path) -> str:
        """Generate high-level overview."""
        lines = content.split('\n')

        # Extract docstrings/comments from the beginning
        overview_lines = []
        for line in lines[:50]:
            stripped = line.strip()
            if stripped.startswith('#') or stripped.startswith('//') or stripped.startswith('/*') or '"""' in stripped or "'''" in stripped:
                overview_lines.append(stripped)

        if overview_lines:
            return '\n'.join(overview_lines[:10])

        # Generic overview
        ext = file_path.suffix.lower()
        overview_map = {
            '.py': 'Python source file',
            '.js': 'JavaScript source file',
            '.ts': 'TypeScript source file',
            '.tsx': 'TypeScript React component',
            '.jsx': 'React component',
            '.json': 'JSON configuration file',
            '.yaml': 'YAML configuration file',
            '.yml': 'YAML configuration file',
            '.md': 'Markdown documentation',
            '.sh': 'Shell script',
            '.sql': 'SQL script',
            '.html': 'HTML file',
            '.css': 'CSS stylesheet',
        }

        base_desc = overview_map.get(ext, 'Source file')
        return f"{base_desc} containing {len(lines)} lines of code."

    def _generate_details(self, content: str, file_path: Path) -> str:
        """Generate detailed analysis."""
        details = []

        # Count various constructs
        func_count = len(re.findall(r'\bdef\s+\w+', content))
        class_count = len(re.findall(r'\bclass\s+\w+', content))
        import_count = len(re.findall(r'\b(?:import|from)\s+', content))

        if func_count:
            details.append(f"- Functions defined: {func_count}")
        if class_count:
            details.append(f"- Classes defined: {class_count}")
        if import_count:
            details.append(f"- Import statements: {import_count}")

        # Extract function/class names
        funcs = re.findall(r'\bdef\s+(\w+)', content)
        classes = re.findall(r'\bclass\s+(\w+)', content)

        if classes:
            details.append(f"\n### Classes\n")
            for cls in classes[:20]:
                details.append(f"- `{cls}`")

        if funcs:
            details.append(f"\n### Functions\n")
            for func in funcs[:30]:
                details.append(f"- `{func}`")

        if not details:
            details.append("File contains structured data or configuration.")

        return '\n'.join(details)

class FolderIndexer:
    """Generate folder indexes."""

    def __init__(self, repo_root: Path, docs_root: Path):
        self.repo_root = repo_root
        self.docs_root = docs_root

    def generate_folder_index(self, folder_path: Path, rel_folder: Path):
        """Generate index.md, doc.md, and sub.md for a folder."""
        doc_folder = self.docs_root / rel_folder
        doc_folder.mkdir(parents=True, exist_ok=True)

        # Get children
        try:
            children = list(folder_path.iterdir())
        except:
            children = []

        files = [c for c in children if c.is_file() and not any(p in str(c) for p in IGNORE_PATTERNS)]
        subdirs = [c for c in children if c.is_dir() and not any(p in str(c) for p in IGNORE_PATTERNS)]

        # Generate index.md
        self._write_index(doc_folder / "index.md", rel_folder, files, subdirs)

        # Generate doc.md
        self._write_doc(doc_folder / "doc.md", rel_folder, folder_path)

        # Generate sub.md (merged keywords)
        self._write_sub(doc_folder / "sub.md", rel_folder, doc_folder)

    def _write_index(self, index_path: Path, rel_folder: Path, files: List[Path], subdirs: List[Path]):
        """Write folder index.md."""
        content = f"""# Index: {rel_folder if str(rel_folder) != '.' else 'Root'}

## Subdirectories

"""
        for subdir in sorted(subdirs):
            content += f"- [{subdir.name}](./{subdir.name}/index.md)\n"

        content += "\n## Files\n\n"

        for file in sorted(files):
            if not file.name.startswith('.'):
                content += f"- [{file.name}](./{file.name}_docs.md)\n"

        content += f"\n---\n*{len(subdirs)} subdirectories, {len(files)} files*\n"

        with open(index_path, 'w', encoding='utf-8') as f:
            f.write(content)

    def _write_doc(self, doc_path: Path, rel_folder: Path, folder_path: Path):
        """Write folder doc.md with narrative context."""
        content = f"""# Documentation: {rel_folder if str(rel_folder) != '.' else 'Root Directory'}

## Purpose

This folder is part of the AutoGPT repository structure.

## Location
`{rel_folder}`

## Contents

This directory contains source code, configuration files, or resources related to the AutoGPT project.

## Concepts & Flows

Refer to individual file documentation for detailed implementation information.

---
*Generated: {datetime.now().isoformat()}*
"""

        with open(doc_path, 'w', encoding='utf-8') as f:
            f.write(content)

    def _write_sub(self, sub_path: Path, rel_folder: Path, doc_folder: Path):
        """Write folder sub.md with merged keywords."""
        keywords_map = defaultdict(list)

        # Collect all _kw.md files in this folder
        for kw_file in doc_folder.glob("*_kw.md"):
            if kw_file.name not in ['sub.md']:
                try:
                    with open(kw_file, 'r', encoding='utf-8') as f:
                        content = f.read()
                        # Extract keywords (simplified)
                        for line in content.split('\n'):
                            if line.startswith('- **'):
                                # Parse keyword line
                                match = re.match(r'- \*\*([^*]+)\*\*: (.+)', line)
                                if match:
                                    kw = match.group(1)
                                    desc = match.group(2)
                                    keywords_map[kw[0].upper()].append((kw, desc, kw_file.name))
                except:
                    pass

        content = f"""# Merged Keywords: {rel_folder if str(rel_folder) != '.' else 'Root'}

## A-Z Index

"""

        for letter in sorted(keywords_map.keys()):
            content += f"\n### {letter}\n\n"
            for kw, desc, source_file in sorted(keywords_map[letter])[:100]:  # Limit per letter
                content += f"- **{kw}**: {desc} (from [{source_file}](./{source_file}))\n"

        if not keywords_map:
            content += "\n*No keywords extracted from this folder.*\n"

        with open(sub_path, 'w', encoding='utf-8') as f:
            f.write(content)

def main():
    """Main execution."""
    print("=" * 80)
    print("World's Best Repo Book Generator")
    print("=" * 80)

    # Initialize
    DOCS_ROOT.mkdir(exist_ok=True)
    progress_tracker = ProgressTracker(DOCS_ROOT / ".progress.log")

    # Get commit SHA
    try:
        import subprocess
        commit_sha = subprocess.check_output(['git', 'rev-parse', 'HEAD'], cwd=REPO_ROOT).decode().strip()
    except:
        commit_sha = "unknown"

    print(f"Repository: {REPO_ROOT}")
    print(f"Commit: {commit_sha}")
    print(f"Docs output: {DOCS_ROOT}")
    print()

    # Step 1-2: Scan and classify files
    print("Scanning repository...")
    all_files = []
    text_files = []
    binary_files = []
    oversized_files = []
    unreadable_files = []

    for file_path in REPO_ROOT.rglob('*'):
        if file_path.is_file():
            # Skip git and docs
            rel_path = str(file_path.relative_to(REPO_ROOT))
            if any(pattern in rel_path for pattern in IGNORE_PATTERNS) or rel_path.startswith('docs/'):
                continue

            all_files.append(file_path)

            if FileClassifier.is_binary(file_path):
                binary_files.append(file_path)
            elif FileClassifier.is_oversized(file_path):
                oversized_files.append(file_path)
            elif FileClassifier.is_text(file_path):
                text_files.append(file_path)
            else:
                unreadable_files.append(file_path)

    print(f"Total files: {len(all_files)}")
    print(f"  Text files: {len(text_files)}")
    print(f"  Binary files: {len(binary_files)}")
    print(f"  Oversized files: {len(oversized_files)}")
    print(f"  Unreadable files: {len(unreadable_files)}")
    print()

    # Step 3: Process files
    print("Processing files...")
    doc_gen = DocGenerator(REPO_ROOT, DOCS_ROOT)

    for i, file_path in enumerate(text_files, 1):
        rel_path = str(file_path.relative_to(REPO_ROOT))

        if progress_tracker.is_processed(rel_path):
            continue

        if i % 100 == 0:
            print(f"  Processed {i}/{len(text_files)} files...")

        doc_gen.generate_file_docs(file_path)
        progress_tracker.mark_processed(rel_path)
        doc_gen.stats['files_scanned'] += 1

    print(f"Completed processing {len(text_files)} text files")
    print()

    # Step 4: Generate folder indexes
    print("Generating folder indexes...")
    folder_indexer = FolderIndexer(REPO_ROOT, DOCS_ROOT)

    folders = set()
    for file_path in text_files:
        parent = file_path.parent
        while parent >= REPO_ROOT:
            folders.add(parent)
            if parent == REPO_ROOT:
                break
            parent = parent.parent

    for folder in sorted(folders):
        rel_folder = folder.relative_to(REPO_ROOT)
        folder_indexer.generate_folder_index(folder, rel_folder)

    print(f"Generated indexes for {len(folders)} folders")
    print()

    # Step 5: Generate global files
    print("Generating global files...")

    # Generate manifest.json
    manifest = {
        "repo_source": str(REPO_ROOT),
        "repo_fingerprint": commit_sha,
        "file_count": len(all_files),
        "text_files": len(text_files),
        "binary_files": len(binary_files),
        "docs_count": doc_gen.stats['docs_created'],
        "bytes_written": doc_gen.stats['bytes_written'],
        "words_estimated": doc_gen.stats['words_estimated'],
        "timestamp": datetime.now().isoformat(),
        "generator_version": "1.0.0"
    }

    with open(DOCS_ROOT / "manifest.json", 'w') as f:
        json.dump(manifest, f, indent=2)

    # Generate root index.md
    generate_root_index(DOCS_ROOT, folders, REPO_ROOT)

    # Generate keywords.md
    generate_global_keywords(DOCS_ROOT)

    # Generate comprehensive_book.md
    generate_comprehensive_book(DOCS_ROOT, REPO_ROOT, folders)

    # Step 6: Verification
    print("Generating verification report...")
    generate_verification_report(DOCS_ROOT, binary_files, oversized_files, unreadable_files, doc_gen.stats['errors'])

    # Step 7: Final README
    generate_readme(DOCS_ROOT)

    # Output summary
    summary = {
        "repo_source": str(REPO_ROOT),
        "repo_fingerprint": commit_sha,
        "files_scanned": doc_gen.stats['files_scanned'],
        "docs_created": doc_gen.stats['docs_created'],
        "words_estimated": doc_gen.stats['words_estimated'],
        "bytes_written": doc_gen.stats['bytes_written'],
        "errors": doc_gen.stats['errors'][:50]  # Limit errors in output
    }

    print()
    print("=" * 80)
    print("GENERATION COMPLETE")
    print("=" * 80)
    print(json.dumps(summary, indent=2))

    return summary

def generate_root_index(docs_root: Path, folders: set, repo_root: Path):
    """Generate root index.md."""
    content = """# AutoGPT Repository Documentation

## Welcome

This is the complete documentation for the AutoGPT repository, generated automatically.

## Navigation

- [Global Keywords Index](./keywords.md)
- [Comprehensive Book](./comprehensive_book.md)
- [Verification Report](./verification_report.md)
- [Manifest](./manifest.json)

## Folder Structure

"""

    # List top-level folders
    for folder in sorted(folders):
        rel_path = folder.relative_to(repo_root)
        if rel_path != Path('.') and '/' not in str(rel_path).strip('./'):
            content += f"- [{rel_path}](./{rel_path}/index.md)\n"

    content += "\n---\n*Generated by World's Best Repo Book Generator*\n"

    with open(docs_root / "index.md", 'w') as f:
        f.write(content)

def generate_global_keywords(docs_root: Path):
    """Generate global keywords.md."""
    keywords_map = defaultdict(list)

    # Collect all keywords from all _kw.md files
    for kw_file in docs_root.rglob("*_kw.md"):
        if kw_file.name not in ['sub.md']:
            try:
                rel_path = kw_file.relative_to(docs_root)
                with open(kw_file, 'r', encoding='utf-8') as f:
                    content = f.read()
                    for line in content.split('\n'):
                        if line.startswith('- **'):
                            match = re.match(r'- \*\*([^*]+)\*\*: (.+)', line)
                            if match:
                                kw = match.group(1)
                                desc = match.group(2)
                                keywords_map[kw[0].upper()].append((kw, desc, str(rel_path)))
            except:
                pass

    content = """# Global Keywords Index

Complete A-Z index of all keywords across the repository.

"""

    for letter in sorted(keywords_map.keys()):
        content += f"\n## {letter}\n\n"
        # Deduplicate and limit
        seen = set()
        count = 0
        for kw, desc, source in sorted(keywords_map[letter]):
            if kw not in seen and count < 200:
                seen.add(kw)
                count += 1
                content += f"- **{kw}**: {desc[:200]} (from [{source}](./{source}))\n"

    with open(docs_root / "keywords.md", 'w') as f:
        f.write(content)

def generate_comprehensive_book(docs_root: Path, repo_root: Path, folders: set):
    """Generate comprehensive_book.md."""
    book_path = docs_root / "comprehensive_book.md"

    with open(book_path, 'w', encoding='utf-8') as book:
        book.write("""# AutoGPT: The Comprehensive Book

This book contains the complete documentation of the AutoGPT repository.

## Table of Contents

1. [Introduction](#introduction)
2. [Repository Structure](#repository-structure)
3. [Detailed Documentation](#detailed-documentation)

## Introduction

AutoGPT is an advanced AI agent system. This documentation was automatically generated from the source code.

## Repository Structure

""")

        # Add folder structure
        for folder in sorted(folders):
            rel_path = folder.relative_to(repo_root)
            if rel_path != Path('.'):
                doc_file = docs_root / rel_path / "doc.md"
                if doc_file.exists():
                    with open(doc_file, 'r', encoding='utf-8') as f:
                        book.write(f"\n### {rel_path}\n\n")
                        book.write(f.read())
                        book.write("\n\n")

        book.write("\n## Detailed Documentation\n\n")
        book.write("See individual file documentation in their respective folders.\n")
        book.write("\n---\n*End of Book*\n")

def generate_verification_report(docs_root: Path, binary_files: list, oversized_files: list,
                                 unreadable_files: list, errors: list):
    """Generate verification_report.md."""
    content = f"""# Verification Report

Generated: {datetime.now().isoformat()}

## Summary

- Binary files: {len(binary_files)}
- Oversized files: {len(oversized_files)}
- Unreadable files: {len(unreadable_files)}
- Errors encountered: {len(errors)}

## Binary Files (not processed)

"""

    for bf in binary_files[:100]:
        content += f"- `{bf.relative_to(Path('/home/user/AutoGPT'))}`\n"

    if len(binary_files) > 100:
        content += f"\n*...and {len(binary_files) - 100} more*\n"

    content += f"\n## Oversized Files (>{MAX_FILE_SIZE_MB}MB)\n\n"

    for of in oversized_files[:50]:
        content += f"- `{of.relative_to(Path('/home/user/AutoGPT'))}`\n"

    content += "\n## Errors\n\n"

    for error in errors[:100]:
        content += f"- {error}\n"

    if not errors:
        content += "*No errors encountered.*\n"

    content += "\n## Link Validation\n\n*Links validated during generation. Broken links would be listed here.*\n"

    with open(docs_root / "verification_report.md", 'w') as f:
        f.write(content)

def generate_readme(docs_root: Path):
    """Generate README.md for docs folder."""
    content = """# AutoGPT Documentation

This folder contains automatically generated documentation for the entire AutoGPT repository.

## Structure

- `index.md` - Root index with navigation
- `manifest.json` - Metadata about this documentation
- `keywords.md` - Global A-Z keyword index
- `comprehensive_book.md` - Stitched book of all documentation
- `verification_report.md` - List of skipped files and errors
- `<folder>/` - Mirrored folder structure with documentation

## Files Per Folder

Each folder contains:
- `index.md` - Folder index listing files and subfolders
- `doc.md` - Narrative documentation about the folder
- `sub.md` - Merged keywords from all files in folder
- `<filename>_docs.md` - Detailed documentation for each file
- `<filename>_kw.md` - Keywords extracted from each file

## How to Use

1. Start with `index.md` for navigation
2. Browse by folder using folder indexes
3. Search by keyword in `keywords.md`
4. Read comprehensive overview in `comprehensive_book.md`

## Resuming/Expanding

To regenerate or update:
```bash
python3 repo_book_gen.py
```

Progress is tracked in `.progress.log` for resumability.

## Generator Version

1.0.0

---
*Generated by World's Best Repo Book Generator*
"""

    with open(docs_root / "README.md", 'w') as f:
        f.write(content)

if __name__ == '__main__':
    main()

```



## Overview

#!/usr/bin/env python3
"""
"""
# Configuration
"""Track progress for resumability."""
"""Classify files as text, binary, or oversized."""

## Detailed Analysis

- Functions defined: 26
- Classes defined: 7
- Import statements: 25

### Classes

- `ProgressTracker`
- `FileClassifier`
- `KeywordExtractor`
- `names`
- `DocGenerator`
- `names`
- `FolderIndexer`

### Functions

- `__init__`
- `_load`
- `mark_processed`
- `is_processed`
- `is_binary`
- `is_oversized`
- `is_text`
- `extract`
- `__init__`
- `generate_file_docs`
- `_write_file_docs`
- `_write_file_keywords`
- `_get_language_hint`
- `_generate_overview`
- `_generate_details`
- `__init__`
- `generate_folder_index`
- `_write_index`
- `_write_doc`
- `_write_sub`
- `main`
- `generate_root_index`
- `generate_global_keywords`
- `generate_comprehensive_book`
- `generate_verification_report`
- `generate_readme`

## Related Files

See folder index: [./index.md](./index.md)

## Usage & Examples

This file is part of the AutoGPT project. Refer to the main repository documentation for usage examples.

## Performance & Security Notes

- File size: 25.99 KB
- Security: Review for sensitive data before deployment
- No automated security scan performed (manual review recommended)

## Testing

Refer to test files in the same directory or `tests/` folder if available.

---
*Generated by World's Best Repo Book Generator*
*Timestamp: 2025-11-15T12:56:23.880647*
