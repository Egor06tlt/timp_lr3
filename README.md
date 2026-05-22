import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin
import datetime
import calendar
import time
import sqlite3

base = "https://lk.samgtu.ru"
login_url = "https://lk.samgtu.ru/site/login?login_url=%2Fdistancelearning%2Fdistancelearning%2Findex"
index_url = "https://lk.samgtu.ru/distancelearning/distancelearning/index"
api_url = "https://lk.samgtu.ru/api/common/distancelearning"

def init_db():
    conn = sqlite3.connect("schedule.db")
    cursor = conn.cursor()
    
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS teachers (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            full_name TEXT UNIQUE NOT NULL
        )
    ''')
    
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS lessons (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            teacher_id INTEGER,
            name TEXT NOT NULL,
            date TEXT NOT NULL,
            time TEXT NOT NULL,
            lesson_type TEXT,
            groups TEXT,
            url TEXT,
            start_datetime TEXT,
            FOREIGN KEY (teacher_id) REFERENCES teachers(id)
        )
    ''')
    
    conn.commit()
    conn.close()

def get_or_create_teacher(full_name):
    if not full_name or full_name.strip() == "":
        return None
    
    conn = sqlite3.connect("schedule.db")
    cursor = conn.cursor()
    
    cursor.execute("SELECT id FROM teachers WHERE full_name = ?", (full_name,))
    result = cursor.fetchone()
    
    if result:
        teacher_id = result[0]
    else:
        cursor.execute("INSERT INTO teachers (full_name) VALUES (?)", (full_name,))
        conn.commit()
        teacher_id = cursor.lastrowid
    
    conn.close()
    return teacher_id

def save_lesson(lesson_data):
    conn = sqlite3.connect("schedule.db")
    cursor = conn.cursor()
    
    teacher_id = get_or_create_teacher(lesson_data.get("teacher"))
    
    cursor.execute('''
        INSERT OR REPLACE INTO lessons 
        (teacher_id, name, date, time, lesson_type, groups, url, start_datetime)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?)
    ''', (
        teacher_id,
        lesson_data.get("name", ""),
        lesson_data.get("date", ""),
        lesson_data.get("time", ""),
        lesson_data.get("vid", ""),
        lesson_data.get("group", ""),
        lesson_data.get("url", ""),
        lesson_data.get("datetime", "")
    ))
    
    conn.commit()
    conn.close()


def save_lessons_batch(lessons):
    saved_count = 0
    for lesson in lessons:
        try:
            save_lesson(lesson)
            saved_count += 1
        except Exception as e:
            print(f"Ошибка сохранения: {e}")
    return saved_count


def get_lessons_from_db(date_filter=None, teacher_filter=None, subject_filter=None):
    conn = sqlite3.connect("schedule.db")
    cursor = conn.cursor()
    
    query = '''
        SELECT l.*, t.full_name as teacher_name
        FROM lessons l
        LEFT JOIN teachers t ON l.teacher_id = t.id
        WHERE 1=1
    '''
    params = []
    
    if date_filter:
        query += " AND l.date = ?"
        params.append(date_filter)
    
    if teacher_filter:
        query += " AND t.full_name LIKE ?"
        params.append(f"%{teacher_filter}%")
    
    if subject_filter:
        query += " AND l.name LIKE ?"
        params.append(f"%{subject_filter}%")
    
    query += " ORDER BY l.date, l.time"
    
    cursor.execute(query, params)
    rows = cursor.fetchall()
    
    lessons = []
    for row in rows:
        lessons.append({
            "id": row[0],
            "teacher_id": row[1],
            "name": row[2],
            "date": row[3],
            "time": row[4],
            "lesson_type": row[5],
            "groups": row[6],
            "url": row[7],
            "start_datetime": row[8],
            "teacher_name": row[9]
        })
    conn.close()
    return lessons

def get_lessons_count():
    conn = sqlite3.connect("schedule.db")
    cursor = conn.cursor()
    cursor.execute("SELECT COUNT(*) FROM lessons")
    count = cursor.fetchone()[0]
    conn.close()
    return count

def get_csrf(s):
    r = s.get(login_url)
    soup = BeautifulSoup(r.text, "html.parser")
    token = soup.find("input", {"name": "_csrf"})
    if token:
        return token.get("value")
    meta = soup.find("meta", {"name": "csrf-token"})
    if meta:
        return meta.get("content")
    return ""


def login(s, username, password):
    csrf = get_csrf(s)
    data = {
        "_csrf": csrf,
        "LoginForm[username]": username,
        "LoginForm[password]": password,
        "LoginForm[rememberMe]": "0"
    }
    s.post(login_url, data=data)
    r = s.get(index_url)
    if "loginform[username]" in r.text.lower():
        return False
    return True


def get_dates_for_month(year, month):
    start = datetime.date(year, month, 1)
    last_day = datetime.date(year, month, calendar.monthrange(year, month)[1])
    end = last_day
    return start.isoformat(), end.isoformat()


def get_dates_for_week(start_date):
    start = start_date - datetime.timedelta(days=start_date.weekday())
    end = start + datetime.timedelta(days=7)
    return start.isoformat(), end.isoformat()


def get_dates_for_range(start_date, end_date):
    return start_date.isoformat(), end_date.isoformat()


def select_date_range():
    print("\nВыберите период:")
    print("1 - Выбрать расписание за текущий месяц")
    print("2 - Выбрать расписание в конкретный месяц")
    print("3 - Выбрать расписание в конкретную неделю")
    print("4 - Выбрать самому диапазон расписания")
    print("0 - Выход в главное меню")
    
    choice = input("Ваш выбор: ")
    today = datetime.date.today()
    current_year = today.year
    
    if choice == "1":
        return get_dates_for_month(today.year, today.month)
    elif choice == "2":
        year = int(input("Введите год (например, 2026): "))
        if year > current_year:
            print(f"\nОшибка: Год {year} больше текущего {current_year}. Возврат в главное меню.")
            return None, None
        month = int(input("Введите месяц (1-12): "))
        if month < 1 or month > 12:
            print("\nОшибка: Месяц должен быть от 1 до 12. Возврат в главное меню.")
            return None, None
        return get_dates_for_month(year, month)
    elif choice == "3":
        print("\nВведите любой день нужной недели:")
        year = int(input("Год: "))
        if year > current_year:
            print(f"\nОшибка: Год {year} больше текущего {current_year}. Возврат в главное меню.")
            return None, None
        month = int(input("Месяц: "))
        if month < 1 or month > 12:
            print("\nОшибка: Месяц должен быть от 1 до 12. Возврат в главное меню.")
            return None, None
        day = int(input("День: "))
        if day < 1 or day > 31:
            print("\nОшибка: День должен быть от 1 до 31. Возврат в главное меню.")
            return None, None
        try:
            date = datetime.date(year, month, day)
        except ValueError:
            print("\nОшибка: Такой даты не существует. Возврат в главное меню.")
            return None, None
        return get_dates_for_week(date)
    elif choice == "4":
        print("\nВведите начальную дату:")
        year1 = int(input("Год: "))
        if year1 > current_year:
            print(f"\nОшибка: Год {year1} больше текущего {current_year}. Возврат в главное меню.")
            return None, None
        month1 = int(input("Месяц: "))
        if month1 < 1 or month1 > 12:
            print("\nОшибка: Месяц должен быть от 1 до 12. Возврат в главное меню.")
            return None, None
        day1 = int(input("День: "))
        if day1 < 1 or day1 > 31:
            print("\nОшибка: День должен быть от 1 до 31. Возврат в главное меню.")
            return None, None
        try:
            start_date = datetime.date(year1, month1, day1)
        except ValueError:
            print("\nОшибка: Такой даты не существует. Возврат в главное меню.")
            return None, None
        print("\nВведите конечную дату:")
        year2 = int(input("Год: "))
        if year2 > current_year:
            print(f"\nОшибка: Год {year2} больше текущего {current_year}. Возврат в главное меню.")
            return None, None
        month2 = int(input("Месяц: "))
        if month2 < 1 or month2 > 12:
            print("\nОшибка: Месяц должен быть от 1 до 12. Возврат в главное меню.")
            return None, None
        day2 = int(input("День: "))
        if day2 < 1 or day2 > 31:
            print("\nОшибка: День должен быть от 1 до 31. Возврат в главное меню.")
            return None, None
        try:
            end_date = datetime.date(year2, month2, day2)
        except ValueError:
            print("\nОшибка: Такой даты не существует. Возврат в главное меню.")
            return None, None
        if start_date > end_date:
            print("\nОшибка: Начальная дата не может быть позже конечной. Возврат в главное меню.")
            return None, None
        return get_dates_for_range(start_date, end_date)
    elif choice == "0":
        return None, None
    else:
        print("Неверный выбор. Возврат в главное меню.")
        return None, None

def get_data(session, start_date=None, end_date=None, timezone_offset="+04:00"):
    max_retries = 3
    if start_date is None or end_date is None:
        start_date, end_date = select_date_range()
        if start_date is None and end_date is None:
            return None
    
    for attempt in range(max_retries):
        try:
            params = {
                "start": start_date + "T00:00:00" + timezone_offset,
                "end": end_date + "T00:00:00" + timezone_offset,
                "timeZone": "local"
            }
            headers = {
                "X-Requested-With": "XMLHttpRequest",
                "Referer": index_url,
            }
            print(f"\nВаше расписание с {start_date} по {end_date}")
            r = session.get(api_url, params=params, headers=headers, timeout=30)
            r.raise_for_status()
            data = r.json()
            if isinstance(data, list):
                return data
            if isinstance(data, dict):
                return data.get("events") or data.get("items") or data.get("data") or []
            return []
        except (requests.exceptions.ChunkedEncodingError,
                requests.exceptions.ConnectionError,
                requests.exceptions.Timeout) as e:
            print(f"Ошибка получения данных (попытка {attempt + 1}/{max_retries}): {e}")
            if attempt < max_retries - 1:
                time.sleep(2)
            else:
                print("Не удалось получить данные после нескольких попыток")
                return []
        except ValueError as e:
            print(f"Ошибка парсинга JSON: {e}")
            return []

def format_datetime(text):
    try:
        d = datetime.datetime.fromisoformat(text)
        return d.strftime("%d.%m.%Y %H:%M")
    except:
        return text

def format_date_only(text):
    try:
        d = datetime.datetime.fromisoformat(text)
        return d.strftime("%d.%m.%Y")
    except:
        return text.split()[0] if " " in text else text

def format_time_only(text):
    try:
        d = datetime.datetime.fromisoformat(text)
        return d.strftime("%H:%M")
    except:
        return text.split()[1] if " " in text and len(text.split()) > 1 else ""


def parse_description(text):
    if not text:
        return "", "", "", ""
    try:
        soup = BeautifulSoup(text, "html.parser")
        arr = [x.strip() for x in soup.stripped_strings]
        teacher = arr[1] if len(arr) > 1 else ""
        vid = arr[2] if len(arr) > 2 else ""
        time = arr[0] if len(arr) > 0 else ""
        group = arr[3] if len(arr) > 3 else ""
        return teacher, vid, time, group
    except:
        return "", "", "", ""


def make_lessons(data):
    result = []
    for x in data:
        if isinstance(x, dict):
            teacher, vid, time, group = parse_description(x.get("description", ""))
            result.append({
                "name": x.get("title", ""),
                "datetime": format_datetime(x.get("start", "")),
                "date": format_date_only(x.get("start", "")),
                "time": format_time_only(x.get("start", "")),
                "url": urljoin(base, x.get("url", "")),
                "teacher": teacher,
                "vid": vid,
                "group": group
            })
    return result

def show_all_lessons_from_db():
    lessons = get_lessons_from_db()
    if not lessons:
        print("В базе данных нет занятий. Сначала загрузите расписание (пункт 1)")
        return
    
    lessons_by_date = {}
    for l in lessons:
        date = l["date"]
        if date not in lessons_by_date:
            lessons_by_date[date] = []
        lessons_by_date[date].append(l)
    
    sorted_dates = sorted(lessons_by_date.keys())
    for date in sorted_dates:
        print(f"\n{date}")
        day_lessons = sorted(lessons_by_date[date], key=lambda x: x["time"])
        for l in day_lessons:
            if l["name"]:
                print(f"  Дисциплина: {l['name']}")
            if l["time"]:
                print(f"  Время: {l['time']}")
            if l["teacher_name"]:
                print(f"  Преподаватель: {l['teacher_name']}")
            if l["lesson_type"]:
                print(f"  Вид занятия: {l['lesson_type']}")
            if l["groups"]:
                print(f"  Группы: {l['groups']}")
            print()


def search_by_day_from_db():
    day = input("Дата (например 01.01.2026): ")
    lessons = get_lessons_from_db(date_filter=day)
    if not lessons:
        print("Ничего не найдено, попробуйте заново\n")
        return
    for l in lessons:
        if l["name"]:
            print(f"Дисциплина: {l['name']}")
        if l["date"]:
            print(f"Дата: {l['date']}")
        if l["time"]:
            print(f"Время: {l['time']}")
        if l["teacher_name"]:
            print("Преподаватель:", l["teacher_name"])
        if l["lesson_type"]:
            print("Вид занятия:", l["lesson_type"])
        if l["groups"]:
            print("Группа:", l["groups"])
        print()


def search_by_subject_from_db(session):
    subject = input("Предмет: ")
    lessons = get_lessons_from_db(subject_filter=subject)
    if not lessons:
        print("Ничего не найдено, попробуйте заново\n")
        return
    for l in lessons:
        if l["name"]:
            print(f"Дисциплина: {l['name']}")
        if l["date"]:
            print(f"Дата: {l['date']}")
        if l["time"]:
            print(f"Время: {l['time']}")
        if l["teacher_name"]:
            print("Преподаватель:", l["teacher_name"])
        if l["lesson_type"]:
            print("Вид занятия:", l["lesson_type"])
        if l["groups"]:
            print("Группа:", l["groups"])
        if l["url"]:
            try:
                r = session.get(l["url"], timeout=30)
                soup = BeautifulSoup(r.text, "html.parser")
                table = soup.find("table")
                if table:
                    for row in table.find_all("tr"):
                        th = row.find("th")
                        td = row.find("td")
                        if th and td:
                            print(th.text.strip() + ":", td.text.strip())
                    print()
            except Exception as e:
                print(f"Ошибка при получении подробностей: {e}\n")
        print()


def search_by_teacher_from_db():
    teacher = input("Преподаватель: ")
    lessons = get_lessons_from_db(teacher_filter=teacher)
    if not lessons:
        print("Ничего не найдено, попробуйте заново\n")
        return
    subjects = []
    for l in lessons:
        if l["name"]:
            print(f"Дисциплина: {l['name']}")
        if l["date"]:
            print(f"Дата: {l['date']}")
        if l["time"]:
            print(f"Время: {l['time']}")
        if l["teacher_name"]:
            print("Преподаватель:", l["teacher_name"])
        if l["lesson_type"]:
            print("Вид занятия:", l["lesson_type"])
        if l["groups"]:
            print("Группа:", l["groups"])
        print()
        if l["name"] not in subjects:
            subjects.append(l["name"])
    print("Предметы:")
    for s in subjects:
        print("-", s)
    print()

def main():
    init_db()
    print("База данных расписания готова работать")
    
    print("Вход в личный кабинет СамГТУ")
    username = input("Логин: ")
    password = input("Пароль: ")
    
    session = requests.Session()
    if not login(session, username, password):
        print("Попробуйте заново")
        return
    print("Вход выполнен")
    
    while True:
        print("\nГлавное меню")
        print("1 - Выбрать диапазон расписания и сохранить в БД")
        print("2 - Поиск расписания по дню (из БД)")
        print("3 - Поиск расписания по предмету (из БД)")
        print("4 - Поиск расписания по преподавателю (из БД)")
        print("5 - Показать всё расписание из БД")
        print("0 - Выход из личного кабинета СамГТУ")
        
        main_choice = input("\nВыбор: ")
        
        if main_choice == "1":
            data = get_data(session)
            if data is None:
                continue
            if not data:
                print("Нет занятий за выбранный вами период")
                continue
            lessons = make_lessons(data)
            if lessons:
                saved = save_lessons_batch(lessons)
                print(f"Сохранено в базу данных: {saved} занятий")
                show_all_lessons_from_db()
            else:
                print("Нет занятий за выбранный вами период")
        
        elif main_choice == "2":
            if get_lessons_count() == 0:
                print("Сначала выберите диапазон расписания (пункт 1)")
                continue
            search_by_day_from_db()
        
        elif main_choice == "3":
            if get_lessons_count() == 0:
                print("Сначала выберите диапазон расписания (пункт 1)")
                continue
            search_by_subject_from_db(session)
        
        elif main_choice == "4":
            if get_lessons_count() == 0:
                print("Сначала выберите диапазон расписания (пункт 1)")
                continue
            search_by_teacher_from_db()
        
        elif main_choice == "5":
            if get_lessons_count() == 0:
                print("Сначала выберите диапазон расписания (пункт 1)")
                continue
            show_all_lessons_from_db()
        
        elif main_choice == "0":
            print("Вы вышли из своего личного кабинета СамГТУ")
            break
        
        else:
            print("Неверный выбор, попробуйте заново")

if __name__ == "__main__":
    main()
