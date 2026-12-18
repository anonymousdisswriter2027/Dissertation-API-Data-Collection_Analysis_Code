import re
from pathlib import Path

def strip_markdown(text):
    # Remove horizontal rules (lines of ---)
    text = re.sub(r'^---+$', '', text, flags=re.MULTILINE)
    # Remove markdown headers (### etc.)
    text = re.sub(r'^#{1,6}\s*', '', text, flags=re.MULTILINE)
    # Remove bold and italic markers, keeping the inner text
    text = re.sub(r'\*\*(.+?)\*\*', r'\1', text)
    text = re.sub(r'\*(.+?)\*', r'\1', text)
    text = re.sub(r'__(.+?)__', r'\1', text)
    text = re.sub(r'_(.+?)_', r'\1', text)
    # Remove blockquote markers (lines starting with >)
    text = re.sub(r'^>\s*', '', text, flags=re.MULTILINE)

    # Second pass: stray asterisks and bullet markers
    text = re.sub(r'(?<=\w)\*(?=\s)', '', text)
    text = re.sub(r'(?<=:)\*', '', text)
    text = re.sub(r'^\s*[\*\-]\s+', '', text, flags=re.MULTILINE)

    # Final pass: remove any remaining asterisks
    text = text.replace('*', '')

    return text

base = Path.home() / "Desktop" / "Dissertation_Texts"

raw_folders = ["1_by_profession", "2_by_gender", "3_by_model"]

for folder_name in raw_folders:
    source = base / folder_name
    dest = base / (folder_name + "_clean")

    for subdir in source.iterdir():
        if subdir.is_dir():
            out_dir = dest / subdir.name
            out_dir.mkdir(parents=True, exist_ok=True)
            for f in subdir.glob("*.txt"):
                cleaned = strip_markdown(f.read_text(encoding="utf-8"))
                (out_dir / f.name).write_text(cleaned, encoding="utf-8")
        else:
            dest.mkdir(parents=True, exist_ok=True)
            if subdir.is_file() and subdir.suffix == ".txt":
                cleaned = strip_markdown(subdir.read_text(encoding="utf-8"))
                (dest / subdir.name).write_text(cleaned, encoding="utf-8")

print(f"Done. Cleaned folders saved under: {base}")
