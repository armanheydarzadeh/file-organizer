from pathlib import Path
import shutil



base_dir = Path(r"D:\Almas rayaneh\PycharmProjects\PythonProject")
target_dir = base_dir/"sorted"


FILE_CATEGORIES = {

    "images": [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".tiff", ".svg", ".webp"],

    "documents": [".pdf", ".doc", ".docx", ".txt", ".xls", ".xlsx", ".ppt", ".pptx"],

    "videos": [".mp4", ".mkv", ".avi", ".mov", ".wmv"],

    "audio": [".mp3", ".wav", ".aac", ".flac", ".ogg"],

    "archives": [".zip", ".rar", ".tar", ".gz", ".7z"]    }



def make_dir():
    for category , _ in FILE_CATEGORIES.items():
        (target_dir / category).mkdir(parents=True , exist_ok=True)


def search_categorize():
    for file in base_dir.rglob("*"):
        for category , extension in FILE_CATEGORIES.items():
            if file.suffix in extension:
                try :
                    shutil.copy(file ,  target_dir / category )
                except shutil.SameFileError:
                    pass




search_categorize()