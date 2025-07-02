import itertools
import streamlit as st
import re
from collections import Counter, defaultdict
import datetime
import urllib.parse
import colorsys

# טעינת קובץ מילים בעברית
def load_hebrew_dictionary(uploaded_file=None):
    try:
        if uploaded_file:
            words = set(word.strip() for word in uploaded_file.read().decode("utf-8").splitlines() if word.strip())
        else:
            with open("hebrew_words.txt", "r", encoding="utf-8") as f:
                words = set(word.strip() for word in f if word.strip())
        if not words:
            st.error("קובץ המילון ריק!")
            return set()
        return words
    except FileNotFoundError:
        st.error("קובץ המילון 'hebrew_words.txt' לא נמצא!")
        return set()
    except Exception as e:
        st.error(f"שגיאה בטעינת קובץ המילון: {e}")
        return set()

# ניקוי טקסט - רק אותיות עבריות
def clean_text(text):
    return re.sub(r"[^א-ת]", "", text)

# בדיקת תקינות מילה מול מאגר אותיות
def is_valid_word(word, letter_bank):
    return Counter(word) <= letter_bank

# יצירת אנגרמות לפי אורך המילים
def generate_categorized_anagrams(sentence, hebrew_dict):
    letters = clean_text(sentence)
    letter_bank = Counter(letters)
    valid_words = [word for word in hebrew_dict if len(word) > 1 and is_valid_word(word, letter_bank)]
    categorized = defaultdict(list)
    for word in valid_words:
        categorized[len(word)].append(word)
    return dict(sorted(categorized.items(), reverse=True))

# יצירת צבע דינמי
def get_dynamic_color(index, total):
    hue = index / max(total, 1)
    rgb = colorsys.hsv_to_rgb(hue, 0.7, 0.9)
    return f"#{int(rgb[0]*255):02x}{int(rgb[1]*255):02x}{int(rgb[2]*255):02x}"

# שמירת תוצאות לקובץ טקסט
def save_results_to_file(results):
    try:
        timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
        filename = f"anagram_results_{timestamp}.txt"
        with open(filename, "w", encoding="utf-8") as f:
            for length, words in results.items():
                f.write(f"\n--- מילים באורך {length} ---\n")
                f.write(", ".join(words) + "\n")
        return filename
    except Exception as e:
        st.error(f"שגיאה בשמירת הקובץ: {e}")
        return None

# יצירת קישור לשיתוף בוואטסאפ
def generate_whatsapp_link(text):
    encoded = urllib.parse.quote(text)
    return f"https://api.whatsapp.com/send?text={encoded}"

# הגדרת ממשק משתמש
st.set_page_config(page_title="יוצר אנגרמות בעברית", layout="wide", page_icon="🧠")

st.markdown("""
    <div style='text-align: center; background-color: #e8f4fc; padding: 25px; border-radius: 15px;'>
        <h1 style='color: #0077b6;'>🎨 יוצר אנגרמות בעברית</h1>
        <p style='font-size:18px;'>מכניסים משפט או מילה, מקבלים מאות אנגרמות מחולקות לפי אורך – בעיצוב צבעוני ומושך</p>
    </div>
""", unsafe_allow_html=True)

# אפשרות להעלאת קובץ מילון
uploaded_file = st.file_uploader("📚 העלה קובץ מילון (אופציונלי, טקסט בפורמט UTF-8)", type="txt")
hebrew_dict = load_hebrew_dictionary(uploaded_file)

user_input = st.text_area("✍️ הכנס מילה או משפט בעברית:", "", height=100)
save_results = st.checkbox("📥 שמור את התוצאות כקובץ")

if st.button("🔍 צור אנגרמות"):
    if not user_input.strip():
        st.warning("אנא הכנס טקסט תקני בעברית")
    elif not re.match(r'^[א-ת\s]*$', user_input.strip()):
        st.warning("אנא הכנס טקסט המכיל רק אותיות עבריות ורווחים!")
    elif not hebrew_dict:
        st.error("לא ניתן ליצור אנגרמות ללא מילון תקין!")
    else:
        with st.spinner("מייצר אנגרמות..."):
            categorized_results = generate_categorized_anagrams(user_input, hebrew_dict)
        total_words = sum(len(words) for words in categorized_results.values())

        if total_words:
            st.success(f"נמצאו {total_words} מילים תקינות על בסיס האותיות שהוזנו!")
            for idx, (length, words) in enumerate(categorized_results.items()):
                color = get_dynamic_color(idx, len(categorized_results))
                st.markdown(f"<h4 style='color:{color};'>🔹 מילים באורך {length} ({len(words)})</h4>", unsafe_allow_html=True)
                st.markdown(", ".join(sorted(words)))

            if save_results:
                filename = save_results_to_file(categorized_results)
                if filename:
                    st.info(f"✅ התוצאות נשמרו לקובץ בשם: {filename}")

            # שיתוף בוואטסאפ
            summary = "\n".join([f"מילים באורך {length}: {', '.join(words[:3])}..." for length, words in categorized_results.items()])
            example_text = f"🎉 מצאתי {total_words} אנגרמות מהמילים: '{user_input}'!\n{summary}\nכנסו לראות: https://hebrew-anagram.streamlit.app"
            link = generate_whatsapp_link(example_text)
            st.markdown(f"[📤 שתף תוצאה בוואטסאפ]({link})", unsafe_allow_html=True)

        else:
            st.error("לא נמצאו מילים תקינות במילון על בסיס האותיות שהוזנו")

st.markdown("""
    <hr style='margin-top:40px;'>
    <div style='text-align: center;'>
        <small style='color:gray;'>מופעל על ידי Python + Streamlit • גרסה מתקדמת וציבורית • כל הזכויות שמורות 🧠</small>
    </div>
""", unsafe_allow_html=True)