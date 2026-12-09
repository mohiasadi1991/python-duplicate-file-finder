import hashlib
from pathlib import Path
from collections import defaultdict


def calculate_hash(file_path):
  sha256 = hashlib.sha256()

  try:
      with file_path.open("rb") as file:
          for chunk in iter(lambda: file.read(65536), b""):
              sha256.update(chunk)

      return sha256.hexdigest()

  except (OSError, PermissionError):
      return None


def find_duplicates(folder):
  files_by_hash = defaultdict(list)

  for file_path in folder.rglob("*"):
      if not file_path.is_file():
          continue

      file_hash = calculate_hash(file_path)

      if file_hash:
          files_by_hash[file_hash].append(file_path)

  return {
      file_hash: paths
      for file_hash, paths in files_by_hash.items()
      if len(paths) > 1
  }


def save_report(duplicates):
  report_path = Path("duplicate_report.txt")

  with report_path.open("w", encoding="utf-8") as report:
      report.write("DUPLICATE FILE REPORT\n")
      report.write("=" * 40 + "\n\n")

      if not duplicates:
          report.write("No duplicate files found.\n")

      for index, paths in enumerate(duplicates.values(), start=1):
          report.write(f"Group {index}\n")

          for path in paths:
              report.write(f"  {path}\n")

          report.write("\n")

  print(f"\nReport saved to: {report_path.resolve()}")


def main():
  print("=== Duplicate File Finder ===")

  folder_input = input("Enter folder path to scan: ").strip()
  folder = Path(folder_input).expanduser()

  if not folder.exists() or not folder.is_dir():
      print("Error: Please enter a valid folder path.")
      return

  print("\nScanning files...")

  duplicates = find_duplicates(folder)

  if not duplicates:
      print("\nNo duplicate files found.")
  else:
      print(f"\nFound {len(duplicates)} duplicate groups!")

      for index, paths in enumerate(duplicates.values(), start=1):
          print(f"\nGroup {index}:")

          for path in paths:
              print(f"  - {path}")

  save_report(duplicates)
  print("\nScan completed!")


if __name__ == "__main__":
  main()
