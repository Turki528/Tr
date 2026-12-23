
==================== README.md ====================

# GradTrack AI — منصة إدارة ومتابعة مشاريع التخرج بالذكاء الاصطناعي

مشروع ويب متكامل وجاهز للتشغيل الفوري بدون الحاجة لتثبيت أي مكتبات خارجية (يعتمد على Python 3 القياسية + SQLite + HTML5/CSS3/JS + WebGL GLSL Shader).

## المكونات والميزات
1. **نظام صلاحيات ثلاثي (3 حسابات):**
   - **الطالب (Student):** لوحة بيانات شخصية توضح هل أنجز شيئاً من المشروع أم لا، عدد المهام المنجزة من الإجمالي، نسبة التقدم بالرسوم البيانية، عدّاد تنازلي حي للوقت المتبقي، تحديث حالة المهام، وعرض ملاحظات المشرف.
   - **المشرف / الدكتور (Supervisor):** قائمة الطلاب، متابعة دقيقة لإنجاز كل طالب، المهام المنجزة والمتبقية، الوقت المتبقي، إضافة ملاحظات وتقييم رقمي، وملخصات الوكيل الذكي.
   - **الأدمن (Admin):** إدارة الحسابات (طالب، مشرف، أدمن)، إدارة المشاريع والمهام، ومراقبة سجل نشاط النظام بالكامل.
2. **شات بوت تفاعلي (Chatbot):** نافذة محادثة ذكية مدمجة مرتبطة ببيانات المشروع للإجابة عن أسئلة الطالب.
3. **وكيل ذكاء اصطناعي (AI Agent):** يحلل حالة الطالب تلقائياً، يحسب مؤشر الخطورة، يقترح الخطوة التالية، ينبّه عند التأخر، ويلخص التقدم للمشرف.
4. **متصفح المشروع (Project Browser):** شجرة ملفات ومجلدات حقيقية لاستعراض هيكل المشروع وقراءة الأكواد وإضافة ملفات مخرجات جديدة.
5. **مؤثر بصري (WebGL / GLSL Shader):** خلفية تفاعلية تستجيب لحركة الماوس ونسبة الإنجاز + مختبر شادر مدمج بـ 3 أنماط GLSL قابلة للتحكم الحي.

## خطوات التشغيل السريعة
1. تأكد من وجود **Python 3.8+** على جهازك.
2. افتح موجه الأوامر (Terminal / CMD) داخل مجلد المشروع، ثم نفّذ:
   ```bash
   python3 app.py
   ```
   *(أو على ويندوز انقر مرتين على `run.bat`، وعلى ماك/لينكس شغّل `./run.sh`)*.
3. افتح المتصفح على الرابط:
   **http://localhost:8080**

## الحسابات التجريبية الجاهزة (Seed Data)
| الدور | البريد الإلكتروني | كلمة المرور | ملاحظات |
|---|---|---|---|
| طالب (متقدم جزئياً) | `student@gradtrack.edu` | `student123` | أنجز 5 من 8 مهام (62.5%) |
| طالب (لم يبدأ بعد) | `omar@gradtrack.edu` | `student123` | أنجز 0 من 5 مهام — يظهر تنبيهات الوكيل الذكي الحرجة |
| طالبة (متقدمة) | `lina@gradtrack.edu` | `student123` | أنجزت 5 من 6 مهام (83.3%) |
| مشرف / دكتور | `doctor@gradtrack.edu` | `doctor123` | يشرف على الطلاب الثلاثة |
| أدمن | `admin@gradtrack.edu` | `admin123` | صلاحيات إدارة كاملة |


==================== ai_engine.py ====================

from datetime import datetime
from typing import Dict, List, Any


def _parse_deadline(deadline_str: str) -> datetime:
    for fmt in ("%Y-%m-%d %H:%M:%S", "%Y-%m-%dT%H:%M", "%Y-%m-%d"):
        try:
            return datetime.strptime(deadline_str, fmt)
        except ValueError:
            continue
    return datetime.now()


def compute_project_metrics(project: Dict[str, Any], tasks: List[Dict[str, Any]]) -> Dict[str, Any]:
    total = len(tasks)
    completed = sum(1 for t in tasks if t["status"] == "completed")
    in_progress = sum(1 for t in tasks if t["status"] == "in_progress")
    pending = total - completed - in_progress
    progress_pct = round((completed / total) * 100, 1) if total > 0 else 0.0
    has_achieved = completed > 0

    deadline_dt = _parse_deadline(project["deadline"])
    now = datetime.now()
    remaining_seconds = max(0, int((deadline_dt - now).total_seconds()))
    remaining_days = remaining_seconds / 86400.0
    is_overdue = deadline_dt < now and completed < total

    # Stage breakdown
    stages_map: Dict[str, Dict[str, int]] = {}
    for t in tasks:
        st = t["stage"]
        if st not in stages_map:
            stages_map[st] = {"total": 0, "completed": 0, "in_progress": 0}
        stages_map[st]["total"] += 1
        if t["status"] == "completed":
            stages_map[st]["completed"] += 1
        elif t["status"] == "in_progress":
            stages_map[st]["in_progress"] += 1

    stage_breakdown = [
        {
            "stage": k,
            "total": v["total"],
            "completed": v["completed"],
            "in_progress": v["in_progress"],
            "percent": round((v["completed"] / v["total"]) * 100, 1) if v["total"] else 0.0,
        }
        for k, v in stages_map.items()
    ]

    return {
        "total_tasks": total,
        "completed_tasks": completed,
        "in_progress_tasks": in_progress,
        "pending_tasks": pending,
        "remaining_tasks": total - completed,
        "progress_pct": progress_pct,
        "has_achieved": has_achieved,
        "achievement_label": (
            f"نعم — أنجز {completed} من أصل {total} مهام ({progress_pct}%)"
            if has_achieved
            else "لا — لم يتم إنجاز أي مهمة من المشروع حتى الآن"
        ),
        "remaining_seconds": remaining_seconds,
        "remaining_days": round(remaining_days, 1),
        "is_overdue": is_overdue,
        "stage_breakdown": stage_breakdown,
    }


def run_ai_agent_analysis(
    student_name: str,
    project: Dict[str, Any],
    tasks: List[Dict[str, Any]],
    notes: List[Dict[str, Any]],
) -> Dict[str, Any]:
    """
    وكيل الذكاء الاصطناعي (AI Agent):
    يحلل بيانات الطالب والمشروع تلقائياً، يحسب مستوى الخطورة،
    يقترح الخطوة التالية بدقة، يصدر تنبيهات التأخر، ويلخص التقدم للمشرف.
    """
    m = compute_project_metrics(project, tasks)
    remaining_tasks = [t for t in tasks if t["status"] != "completed"]

    # Sort remaining tasks: in_progress first, then high priority
    priority_rank = {"high": 0, "medium": 1, "low": 2}
    status_rank = {"in_progress": 0, "pending": 1}
    remaining_tasks.sort(
        key=lambda t: (status_rank.get(t["status"], 2), priority_rank.get(t["priority"], 2))
    )

    # Risk evaluation
    risk_score = 0
    alerts: List[Dict[str, str]] = []

    if m["is_overdue"]:
        risk_score = 95
        alerts.append({
            "level": "critical",
            "title": "تجاوز الموعد النهائي للتسليم",
            "message": f"انتهى موعد التسليم ولا تزال هناك {m['remaining_tasks']} مهام غير مكتملة. يجب التواصل الفوري مع المشرف.",
        })
    elif not m["has_achieved"]:
        risk_score = 88 if m["remaining_days"] <= 10 else 72
        alerts.append({
            "level": "critical",
            "title": "لم يتم إنجاز أي مهمة بعد!",
            "message": f"الطالب {student_name} لم ينجز أي مهمة من المشروع حتى الآن، والمتبقي للتسليم {m['remaining_days']} يوماً فقط.",
        })
    elif m["remaining_days"] <= 5 and m["progress_pct"] < 80:
        risk_score = 80
        alerts.append({
            "level": "warning",
            "title": "خطر التأخر مع اقتراب التسليم",
            "message": f"متبقي {m['remaining_days']} أيام فقط ونسبة الإنجاز {m['progress_pct']}%. يُنصح بتكثيف العمل اليومي فوراً.",
        })
    elif m["progress_pct"] < 40 and m["remaining_days"] <= 14:
        risk_score = 65
        alerts.append({
            "level": "warning",
            "title": "وتيرة الإنجاز أقل من المطلوب",
            "message": f"تم إنجاز {m['completed_tasks']} من {m['total_tasks']} مهام. تحتاج لرفع معدل الإنجاز لتفادي الضغط قبل المناقشة.",
        })
    elif m["progress_pct"] == 100:
        risk_score = 5
        alerts.append({
            "level": "success",
            "title": "المشروع مكتمل بالكامل!",
            "message": "تم إنجاز جميع مهام المشروع بنجاح. راجع العرض التقديمي وجهّز نفسك للمناقشة.",
        })
    else:
        risk_score = max(12, int(45 - (m["progress_pct"] * 0.35)))
        alerts.append({
            "level": "info",
            "title": "التقدم على المسار الصحيح",
            "message": f"وتيرة الإنجاز مستقرة ({m['progress_pct']}%). استمر وفق الخطة المقترحة أدناه.",
        })

    # Health label
    if risk_score >= 75:
        health_status = "حرج — يحتاج تدخل فوري"
        health_code = "critical"
    elif risk_score >= 50:
        health_status = "متأخر — يحتاج تسريع"
        health_code = "warning"
    elif m["progress_pct"] >= 80:
        health_status = "ممتاز — متقدم على الجدول"
        health_code = "excellent"
    else:
        health_status = "جيد — على المسار"
        health_code = "good"

    # Next step suggestion
    if remaining_tasks:
        nxt = remaining_tasks[0]
        pace_days = round(max(0.5, m["remaining_days"] / len(remaining_tasks)), 1)
        next_step = {
            "task_id": nxt["id"],
            "task_title": nxt["title"],
            "stage": nxt["stage"],
            "priority": nxt["priority"],
            "deliverable": nxt["deliverable"] or "مخرج المهمة",
            "recommended_window": f"خلال {pace_days} يوم كحد أقصى",
            "action_plan": [
                f"ابدأ مباشرة بمهمة «{nxt['title']}» ضمن مرحلة ({nxt['stage']}).",
                f"تأكد من تجهيز المخرج المطلوب ({nxt['deliverable'] or 'ملف التوثيق'}) ورفعه في متصفح المشروع.",
                "حدّث حالة المهمة إلى «منجزة» فور الانتهاء ليعيد الوكيل حساب الجدول تلقائياً.",
            ],
        }
    else:
        next_step = {
            "task_id": None,
            "task_title": "التحضير النهائي للمناقشة",
            "stage": "التسليم النهائي",
            "priority": "low",
            "deliverable": "العرض التقديمي النهائي",
            "recommended_window": "قبل موعد المناقشة",
            "action_plan": [
                "راجع جميع ملفات المشروع عبر متصفح المشروع للتأكد من اكتمالها.",
                "تدرّب على عرض الـ Shader ولوحة التحكم في 5 دقائق.",
                "اطّلع على آخر ملاحظات المشرف للتأكد من تنفيذ جميع التعديلات.",
            ],
        }

    # Automated pace calculation
    days_per_task = (
        round(m["remaining_days"] / m["remaining_tasks"], 1)
        if m["remaining_tasks"] > 0
        else 0
    )

    # Executive summary for Supervisor
    latest_note_text = notes[0]["note"] if notes else "لا توجد ملاحظات مسجلة بعد."
    supervisor_summary = (
        f"الطالب {student_name} يعمل على مشروع «{project['title']}». "
        f"حالة الإنجاز: {'أنجز ' + str(m['completed_tasks']) + ' من ' + str(m['total_tasks']) + ' مهام (' + str(m['progress_pct']) + '%)' if m['has_achieved'] else 'لم ينجز أي مهمة حتى الآن (0%)'}. "
        f"الوقت المتبقي للتسليم: {m['remaining_days']} يوماً. "
        f"تقييم الوكيل الذكي: {health_status} (مؤشر الخطورة: {risk_score}/100). "
        f"الخطوة التالية المقترحة: «{next_step['task_title']}». "
        f"آخر ملاحظة مشرف: {latest_note_text}"
    )

    return {
        "health_status": health_status,
        "health_code": health_code,
        "risk_score": risk_score,
        "required_pace": (
            f"مهمة واحدة كل {days_per_task} يوم"
            if m["remaining_tasks"] > 0
            else "اكتملت جميع المهام"
        ),
        "alerts": alerts,
        "next_step": next_step,
        "supervisor_summary": supervisor_summary,
        "generated_at": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
    }


def generate_chatbot_reply(
    user_message: str,
    user: Dict[str, Any],
    project: Dict[str, Any] | None,
    tasks: List[Dict[str, Any]],
    notes: List[Dict[str, Any]],
) -> Dict[str, Any]:
    """
    شات بوت تفاعلي ذكي مرتبط ببيانات المشروع الحالية للمستخدم.
    """
    msg = (user_message or "").strip().lower()
    suggestions = [
        "كم أنجزت من المشروع؟",
        "كم باقي من الوقت؟",
        "ما هي الخطوة التالية؟",
        "ما هي ملاحظات المشرف؟",
        "كيف أجهز عرض المناقشة؟",
    ]

    if not project:
        return {
            "reply": (
                f"أهلاً بك يا {user['full_name']}! أنا المساعد الذكي لمنصة GradTrack. "
                "يمكنك سؤالي عن حالة الطلاب، إدارة المشاريع، كيفية استخدام متصفح المشروع أو مؤثر الـ Shader، أو نصائح تنظيم مشاريع التخرج."
            ),
            "suggestions": [
                "كيف أتابع إنجاز الطلاب؟",
                "كيف يعمل الوكيل الذكي؟",
                "ما هي مكونات النظام؟",
            ],
        }

    m = compute_project_metrics(project, tasks)
    analysis = run_ai_agent_analysis(user["full_name"], project, tasks, notes)

    # Intent matching (Arabic + English keywords)
    if any(k in msg for k in ["كم أنجز", "انجز", "تقدم", "نسبة", "حالة", "progress", "status"]):
        reply = (
            f"📊 **ملخص إنجازك الحالي:**\n"
            f"- هل أنجزت شيئاً من المشروع؟ **{'نعم' if m['has_achieved'] else 'لا، لم تنجز أي مهمة بعد'}**.\n"
            f"- عدد المهام المنجزة: **{m['completed_tasks']} من أصل {m['total_tasks']} مهام** ({m['progress_pct']}%).\n"
            f"- المهام قيد التنفيذ: **{m['in_progress_tasks']}** | المتبقية: **{m['pending_tasks']}**.\n"
            f"- التقييم العام من الوكيل الذكي: **{analysis['health_status']}**."
        )
    elif any(k in msg for k in ["وقت", "باقي", "موعد", "متى", "تسليم", "deadline", "time"]):
        days = int(m["remaining_seconds"] // 86400)
        hours = int((m["remaining_seconds"] % 86400) // 3600)
        reply = (
            f"⏳ **الوقت المتبقي للتسليم:**\n"
            f"متبقي لك **{days} يوم و {hours} ساعة** حتى الموعد النهائي ({project['deadline']}).\n"
            f"لإنهاء الـ {m['remaining_tasks']} مهام المتبقية في الوقت المحدد، يوصي الوكيل الذكي بوتيرة: **{analysis['required_pace']}**."
        )
    elif any(k in msg for k in ["خطوة", "التالي", "ابدأ", "أبدأ", "مهمة", "next", "task", "خطة"]):
        nxt = analysis["next_step"]
        steps_str = "\n".join(f"{idx+1}. {s}" for idx, s in enumerate(nxt["action_plan"]))
        reply = (
            f"🎯 **الخطوة التالية المقترحة لك:**\n"
            f"المهمة ذات الأولوية القصوى الآن هي: **«{nxt['task_title']}»** (مرحلة: {nxt['stage']}).\n"
            f"الإطار الزمني الموصى به: **{nxt['recommended_window']}**.\n\n"
            f"**خطة التنفيذ السريعة:**\n{steps_str}"
        )
    elif any(k in msg for k in ["مشرف", "دكتور", "ملاحظ", "تقييم", "درجة", "supervisor", "note", "grade"]):
        if notes:
            latest = notes[0]
            grade_str = f"{project['grade']}/100" if project.get("grade") is not None else "لم تُرصد بعد"
            reply = (
                f"👨‍🏫 **آخر ملاحظة من المشرف ({latest['created_at']}):**\n"
                f"«{latest['note']}»\n\n"
                f"التقييم الحالي المسجل للمشروع: **{grade_str}**."
            )
        else:
            reply = "لا توجد ملاحظات مسجلة من المشرف حتى الآن. أنجز مهمة وارفع مخرجها في متصفح المشروع ليقوم المشرف بمراجعتها."
    elif any(k in msg for k in ["شادر", "shader", "webgl", "مؤثر", "بصري"]):
        reply = (
            "🎨 **المؤثر البصري (WebGL / GLSL Shader):**\n"
            "النظام يدمج محرك WebGL حقيقي بلغة GLSL يعمل مباشرة على بطاقة الرسوميات:\n"
            "1. خلفية تفاعلية ذكية تتغير ألوانها تلقائياً حسب نسبة إنجاز مشروعك.\n"
            "2. مختبر معاينة داخل قسم **متصفح المشروع / Shader Studio** يتيح لك التبديل بين 3 مؤثرات (الشبكة العصبية، البلازما الكمية، الشبكة الرقمية) والتحكم في سرعتها وكثافتها."
        )
    elif any(k in msg for k in ["ملف", "متصفح", "هيكل", "browser", "files", "كود"]):
        reply = (
            "🗂️ **متصفح المشروع (Project Browser):**\n"
            "يمكنك من خلال تبويب «متصفح المشروع» استعراض شجرة المجلدات الحقيقية للمشروع (المقترح، التصميم، التنفيذ، الاختبار)، قراءة الأكواد والتقارير مباشرة، وحتى إنشاء وحفظ ملفات مخرجات جديدة مرتبطة بمشروعك."
        )
    elif any(k in msg for k in ["مناقش", "عرض", "تقرير", "تقديم", "presentation"]):
        reply = (
            "🎤 **نصائح ذهبية لعرض المناقشة:**\n"
            "1. ابدأ بعرض المشكلة في 60 ثانية ثم انتقل مباشرة للتطبيق العملي الحي.\n"
            "2. استعرض لوحة بيانات الطالب ووضّح كيف يتفاعل الـ AI Agent والـ Shader مع تحديث المهام.\n"
            "3. خصّص شريحة لمعمارية النظام وقاعدة البيانات (موجودة في مجلد `02_Design`).\n"
            "4. اختم بنتائج الاختبارات والتطويرات المستقبلية."
        )
    elif any(k in msg for k in ["مرحبا", "أهلا", "السلام", "هلا", "hi", "hello"]):
        reply = (
            f"وعليكم السلام وأهلاً بك يا {user['full_name']}! 👋\n"
            f"مشروعك «{project['title']}» وصلت نسبة إنجازه إلى **{m['progress_pct']}%**. "
            "كيف أساعدك اليوم؟ يمكنك الضغط على أحد الأسئلة السريعة أدناه أو كتابة سؤالك مباشرة."
        )
    else:
        nxt = analysis["next_step"]
        reply = (
            f"فهمت استفسارك حول مشروع «{project['title']}». "
            f"حالياً أنجزت **{m['completed_tasks']} من {m['total_tasks']} مهام** ({m['progress_pct']}%)، "
            f"ومتبقي **{m['remaining_days']} يوماً** للتسليم.\n"
            f"أنصحك بالتركيز الآن على مهمة **«{nxt['task_title']}»**. "
            "هل تريد تفصيلاً حول الوقت المتبقي، ملاحظات المشرف، أو خطة المناقشة؟"
        )

    return {"reply": reply, "suggestions": suggestions}


==================== app.py ====================

import json
import mimetypes
import os
import secrets
import sys
from datetime import datetime
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

from database import get_connection, init_db, hash_password, log_activity
from ai_engine import compute_project_metrics, run_ai_agent_analysis, generate_chatbot_reply

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
STATIC_DIR = os.path.join(BASE_DIR, "static")
PROJECT_FILES_DIR = os.path.join(BASE_DIR, "sample_project_files")
PORT = int(os.environ.get("PORT", 8080))


def _row_to_dict(row):
    return dict(row) if row is not None else None


def _build_file_tree(root_dir: str, rel_base: str = ""):
    items = []
    if not os.path.exists(root_dir):
        return items
    for entry in sorted(os.listdir(root_dir)):
        full_path = os.path.join(root_dir, entry)
        rel_path = os.path.join(rel_base, entry).replace("\\", "/")
        if os.path.isdir(full_path):
            items.append({
                "name": entry,
                "path": rel_path,
                "type": "folder",
                "children": _build_file_tree(full_path, rel_path),
            })
        else:
            size_bytes = os.path.getsize(full_path)
            ext = os.path.splitext(entry)[1].lower()
            items.append({
                "name": entry,
                "path": rel_path,
                "type": "file",
                "ext": ext,
                "size": size_bytes,
            })
    return items


class GradTrackHandler(BaseHTTPRequestHandler):
    def log_message(self, format, *args):
        sys.stdout.write(f"[{datetime.now().strftime('%H:%M:%S')}] {format % args}\n")
        sys.stdout.flush()

    def _send_json(self, data, status=200):
        payload = json.dumps(data, ensure_ascii=False).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(payload)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(payload)

    def _read_json_body(self):
        length = int(self.headers.get("Content-Length", 0))
        if length == 0:
            return {}
        raw = self.rfile.read(length)
        try:
            return json.loads(raw.decode("utf-8"))
        except json.JSONDecodeError:
            return {}

    def _get_current_user(self, conn):
        auth = self.headers.get("Authorization", "")
        token = auth.replace("Bearer ", "").strip()
        if not token:
            return None
        row = conn.execute(
            """SELECT u.id, u.full_name, u.email, u.role, u.department, u.created_at
               FROM sessions s JOIN users u ON s.user_id = u.id
               WHERE s.token = ?""",
            (token,),
        ).fetchone()
        return _row_to_dict(row)

    def _serve_static(self, req_path: str):
        if req_path == "/" or req_path == "":
            req_path = "/index.html"
        safe_rel = os.path.normpath(req_path.lstrip("/"))
        if safe_rel.startswith(".."):
            self.send_error(403, "Forbidden")
            return
        full_path = os.path.join(STATIC_DIR, safe_rel)
        if not os.path.isfile(full_path):
            self.send_error(404, "Not Found")
            return
        mime, _ = mimetypes.guess_type(full_path)
        if not mime:
            mime = "application/octet-stream"
        if mime.startswith("text/") or mime in ("application/javascript", "application/json"):
            mime += "; charset=utf-8"
        with open(full_path, "rb") as f:
            content = f.read()
        self.send_response(200)
        self.send_header("Content-Type", mime)
        self.send_header("Content-Length", str(len(content)))
        self.end_headers()
        self.wfile.write(content)

    # ---------------- GET ----------------
    def do_GET(self):
        parsed = urlparse(self.path)
        path = parsed.path
        qs = parse_qs(parsed.query)

        if not path.startswith("/api/"):
            self._serve_static(path)
            return

        conn = get_connection()
        try:
            if path == "/api/health":
                self._send_json({"status": "ok", "server_time": datetime.now().strftime("%Y-%m-%d %H:%M:%S")})
                return

            user = self._get_current_user(conn)
            if not user:
                self._send_json({"error": "يرجى تسجيل الدخول أولاً"}, 401)
                return

            if path == "/api/me":
                self._send_json({"user": user})
                return

            # Student Dashboard (also accessible by supervisor/admin via ?student_id=)
            if path == "/api/student/dashboard":
                target_student_id = user["id"]
                if user["role"] in ("supervisor", "admin") and "student_id" in qs:
                    target_student_id = int(qs["student_id"][0])

                student = _row_to_dict(
                    conn.execute(
                        "SELECT id, full_name, email, role, department FROM users WHERE id = ?",
                        (target_student_id,),
                    ).fetchone()
                )
                project = _row_to_dict(
                    conn.execute(
                        """SELECT p.*, u.full_name AS supervisor_name, u.email AS supervisor_email, u.department AS supervisor_department
                           FROM projects p LEFT JOIN users u ON p.supervisor_id = u.id
                           WHERE p.student_id = ? LIMIT 1""",
                        (target_student_id,),
                    ).fetchone()
                )
                if not project:
                    self._send_json({"student": student, "project": None, "tasks": [], "notes": [], "metrics": None, "ai_agent": None})
                    return

                tasks = [dict(r) for r in conn.execute("SELECT * FROM tasks WHERE project_id = ? ORDER BY id ASC", (project["id"],)).fetchall()]
                notes = [
                    dict(r)
                    for r in conn.execute(
                        """SELECT n.*, u.full_name AS supervisor_name
                           FROM supervisor_notes n JOIN users u ON n.supervisor_id = u.id
                           WHERE n.project_id = ? ORDER BY n.id DESC""",
                        (project["id"],),
                    ).fetchall()
                ]
                metrics = compute_project_metrics(project, tasks)
                ai_agent = run_ai_agent_analysis(student["full_name"], project, tasks, notes)
                self._send_json({
                    "student": {**student, "login_count": int(conn.execute("SELECT COALESCE(login_count,0) FROM users WHERE id = ?", (target_student_id,)).fetchone()[0])},
                    "project": project,
                    "tasks": tasks,
                    "notes": notes,
                    "metrics": metrics,
                    "ai_agent": ai_agent,
                })
                return

            # Supervisor Dashboard
            if path == "/api/supervisor/students":
                if user["role"] not in ("supervisor", "admin"):
                    self._send_json({"error": "غير مصرح لك بالوصول"}, 403)
                    return

                if user["role"] == "admin":
                    projects = [
                        dict(r)
                        for r in conn.execute(
                            """SELECT p.*, s.full_name AS student_name, s.email AS student_email, s.department AS student_department,
                                      sup.full_name AS supervisor_name
                               FROM projects p
                               JOIN users s ON p.student_id = s.id
                               LEFT JOIN users sup ON p.supervisor_id = sup.id
                               ORDER BY p.id ASC"""
                        ).fetchall()
                    ]
                else:
                    projects = [
                        dict(r)
                        for r in conn.execute(
                            """SELECT p.*, s.full_name AS student_name, s.email AS student_email, s.department AS student_department,
                                      sup.full_name AS supervisor_name
                               FROM projects p
                               JOIN users s ON p.student_id = s.id
                               LEFT JOIN users sup ON p.supervisor_id = sup.id
                               WHERE p.supervisor_id = ?
                               ORDER BY p.id ASC""",
                            (user["id"],),
                        ).fetchall()
                    ]

                enriched = []
                for p in projects:
                    tasks = [dict(r) for r in conn.execute("SELECT * FROM tasks WHERE project_id = ? ORDER BY id ASC", (p["id"],)).fetchall()]
                    notes = [
                        dict(r)
                        for r in conn.execute(
                            """SELECT n.*, u.full_name AS supervisor_name
                               FROM supervisor_notes n JOIN users u ON n.supervisor_id = u.id
                               WHERE n.project_id = ? ORDER BY n.id DESC""",
                            (p["id"],),
                        ).fetchall()
                    ]
                    metrics = compute_project_metrics(p, tasks)
                    ai_agent = run_ai_agent_analysis(p["student_name"], p, tasks, notes)
                    p["student_login_count"] = int(conn.execute(
                        "SELECT COALESCE(login_count, 0) FROM users WHERE id = ?", (p["student_id"],)
                    ).fetchone()[0])
                    enriched.append({
                        "project": p,
                        "tasks": tasks,
                        "notes": notes,
                        "metrics": metrics,
                        "ai_agent": ai_agent,
                    })

                at_risk_count = sum(1 for e in enriched if e["ai_agent"]["risk_score"] >= 65)
                achieved_count = sum(1 for e in enriched if e["metrics"]["has_achieved"])
                avg_progress = (
                    round(sum(e["metrics"]["progress_pct"] for e in enriched) / len(enriched), 1)
                    if enriched
                    else 0.0
                )

                self._send_json({
                    "students": enriched,
                    "cohort_summary": {
                        "total_students": len(enriched),
                        "achieved_students": achieved_count,
                        "not_started_students": len(enriched) - achieved_count,
                        "at_risk_students": at_risk_count,
                        "avg_progress": avg_progress,
                    },
                })
                return

            # Admin Overview
            if path == "/api/admin/overview":
                if user["role"] != "admin":
                    self._send_json({"error": "هذه اللوحة مخصصة للأدمن فقط"}, 403)
                    return

                users = [
                    dict(r)
                    for r in conn.execute(
                        "SELECT id, full_name, email, role, department, created_at FROM users ORDER BY id ASC"
                    ).fetchall()
                ]
                projects = [
                    dict(r)
                    for r in conn.execute(
                        """SELECT p.*, s.full_name AS student_name, sup.full_name AS supervisor_name
                           FROM projects p
                           JOIN users s ON p.student_id = s.id
                           LEFT JOIN users sup ON p.supervisor_id = sup.id
                           ORDER BY p.id ASC"""
                    ).fetchall()
                ]
                for p in projects:
                    p_tasks = [dict(r) for r in conn.execute("SELECT * FROM tasks WHERE project_id = ?", (p["id"],)).fetchall()]
                    p["metrics"] = compute_project_metrics(p, p_tasks)
                    p["tasks"] = p_tasks

                logs = [dict(r) for r in conn.execute("SELECT * FROM activity_logs ORDER BY id DESC LIMIT 25").fetchall()]
                total_tasks = conn.execute("SELECT COUNT(*) AS c FROM tasks").fetchone()["c"]
                done_tasks = conn.execute("SELECT COUNT(*) AS c FROM tasks WHERE status = 'completed'").fetchone()["c"]

                self._send_json({
                    "stats": {
                        "total_users": len(users),
                        "students_count": sum(1 for u in users if u["role"] == "student"),
                        "supervisors_count": sum(1 for u in users if u["role"] == "supervisor"),
                        "admins_count": sum(1 for u in users if u["role"] == "admin"),
                        "total_projects": len(projects),
                        "total_tasks": total_tasks,
                        "completed_tasks": done_tasks,
                        "system_status": "نشط ومستقر (SQLite + Python Engine)",
                    },
                    "users": users,
                    "projects": projects,
                    "logs": logs,
                })
                return

            # Project Browser - Tree
            if path == "/api/browser/tree":
                tree = _build_file_tree(PROJECT_FILES_DIR)
                self._send_json({"root": "sample_project_files", "tree": tree})
                return

            # Project Browser - File Content
            if path == "/api/browser/file":
                rel = qs.get("path", [""])[0]
                safe_rel = os.path.normpath(rel.lstrip("/"))
                if not safe_rel or safe_rel.startswith(".."):
                    self._send_json({"error": "مسار غير صالح"}, 400)
                    return
                full_path = os.path.join(PROJECT_FILES_DIR, safe_rel)
                if not os.path.isfile(full_path):
                    self._send_json({"error": "الملف غير موجود"}, 404)
                    return
                with open(full_path, "r", encoding="utf-8", errors="replace") as f:
                    content = f.read()
                self._send_json({
                    "path": safe_rel.replace("\\", "/"),
                    "name": os.path.basename(full_path),
                    "size": os.path.getsize(full_path),
                    "content": content,
                })
                return

            self._send_json({"error": "نقطة النهاية غير موجودة"}, 404)
        finally:
            conn.close()

    # ---------------- POST ----------------
    def do_POST(self):
        parsed = urlparse(self.path)
        path = parsed.path
        body = self._read_json_body()
        conn = get_connection()
        try:
            # Login
            if path == "/api/auth/login":
                email = (body.get("email") or "").strip().lower()
                password = body.get("password") or ""
                row = conn.execute(
                    "SELECT * FROM users WHERE lower(email) = ?", (email,)
                ).fetchone()
                if not row or row["password_hash"] != hash_password(password):
                    self._send_json({"error": "البريد الإلكتروني أو كلمة المرور غير صحيحة"}, 401)
                    return

                conn.execute("UPDATE users SET login_count = COALESCE(login_count, 0) + 1 WHERE id = ?", (row['id'],))
                token = secrets.token_hex(24)
                conn.execute(
                    "INSERT INTO sessions (token, user_id, created_at) VALUES (?, ?, ?)",
                    (token, row["id"], datetime.now().strftime("%Y-%m-%d %H:%M:%S")),
                )
                log_activity(conn, row["full_name"], row["role"], "تسجيل دخول إلى النظام")
                conn.commit()
                self._send_json({
                    "token": token,
                    "user": {
                        "id": row["id"],
                        "full_name": row["full_name"],
                        "email": row["email"],
                        "role": row["role"],
                        "department": row["department"],
                        "login_count": int(row['login_count'] or 0) + 1,
                    },
                })
                return

            user = self._get_current_user(conn)
            if not user:
                self._send_json({"error": "يرجى تسجيل الدخول أولاً"}, 401)
                return

            # Logout
            if path == "/api/auth/logout":
                token = self.headers.get("Authorization", "").replace("Bearer ", "").strip()
                conn.execute("DELETE FROM sessions WHERE token = ?", (token,))
                conn.commit()
                self._send_json({"ok": True})
                return

            # Update Task Status (Student / Supervisor / Admin)
            if path == "/api/tasks/status":
                task_id = int(body.get("task_id", 0))
                new_status = body.get("status", "pending")
                if new_status not in ("pending", "in_progress", "completed"):
                    self._send_json({"error": "حالة غير صالحة"}, 400)
                    return
                if user["role"] not in ("supervisor", "admin"):
                    self._send_json({"error": "تحديد حالة المهام متاح للمشرف فقط"}, 403)
                    return
                task = _row_to_dict(conn.execute(
                    "SELECT t.*, p.supervisor_id FROM tasks t JOIN projects p ON p.id=t.project_id WHERE t.id = ?", (task_id,)
                ).fetchone())
                if not task:
                    self._send_json({"error": "المهمة غير موجودة"}, 404)
                    return
                if user["role"] == "supervisor" and task["supervisor_id"] != user["id"]:
                    self._send_json({"error": "لا يمكنك تعديل مهام طالب غير تابع لإشرافك"}, 403)
                    return
                completed_at = datetime.now().strftime("%Y-%m-%d %H:%M") if new_status == "completed" else None
                conn.execute(
                    "UPDATE tasks SET status = ?, completed_at = ? WHERE id = ?",
                    (new_status, completed_at, task_id),
                )
                status_ar = {"completed": "منجزة", "in_progress": "قيد التنفيذ", "pending": "قيد الانتظار"}[new_status]
                log_activity(conn, user["full_name"], user["role"], f"تحديث حالة المهمة «{task['title']}» إلى ({status_ar})")
                conn.commit()
                self._send_json({"ok": True, "task_id": task_id, "status": new_status})
                return

            # Supervisor Add Note & Rating
            if path == "/api/supervisor/notes":
                if user["role"] not in ("supervisor", "admin"):
                    self._send_json({"error": "غير مصرح لك بإضافة ملاحظات"}, 403)
                    return
                project_id = int(body.get("project_id", 0))
                note_text = (body.get("note") or "").strip()
                rating = body.get("rating")
                if not note_text:
                    self._send_json({"error": "يرجى كتابة نص الملاحظة"}, 400)
                    return
                rating_val = int(rating) if rating not in (None, "") else None
                conn.execute(
                    "INSERT INTO supervisor_notes (project_id, supervisor_id, note, rating, created_at) VALUES (?, ?, ?, ?, ?)",
                    (project_id, user["id"], note_text, rating_val, datetime.now().strftime("%Y-%m-%d %H:%M")),
                )
                if rating_val is not None:
                    conn.execute("UPDATE projects SET grade = ? WHERE id = ?", (rating_val, project_id))
                log_activity(conn, user["full_name"], user["role"], f"أضاف ملاحظة/تقييم للمشروع #{project_id}")
                conn.commit()
                self._send_json({"ok": True})
                return

            # Chatbot
            if path == "/api/chatbot":
                message = body.get("message", "")
                project_id = body.get("project_id")
                project = None
                tasks = []
                notes = []
                if project_id:
                    project = _row_to_dict(conn.execute("SELECT * FROM projects WHERE id = ?", (int(project_id),)).fetchone())
                elif user["role"] == "student":
                    project = _row_to_dict(conn.execute("SELECT * FROM projects WHERE student_id = ? LIMIT 1", (user["id"],)).fetchone())

                if project:
                    tasks = [dict(r) for r in conn.execute("SELECT * FROM tasks WHERE project_id = ?", (project["id"],)).fetchall()]
                    notes = [dict(r) for r in conn.execute("SELECT * FROM supervisor_notes WHERE project_id = ? ORDER BY id DESC", (project["id"],)).fetchall()]

                res = generate_chatbot_reply(message, user, project, tasks, notes)
                self._send_json(res)
                return

            # Project Browser - Create New File
            if path == "/api/browser/create":
                folder = (body.get("folder") or "03_Implementation").strip().strip("/")
                filename = (body.get("filename") or "").strip()
                content = body.get("content") or ""
                if not filename or "/" in filename or "\\" in filename or ".." in filename or ".." in folder:
                    self._send_json({"error": "اسم الملف أو المجلد غير صالح"}, 400)
                    return
                target_dir = os.path.join(PROJECT_FILES_DIR, folder)
                os.makedirs(target_dir, exist_ok=True)
                target_path = os.path.join(target_dir, filename)
                with open(target_path, "w", encoding="utf-8") as f:
                    f.write(content)
                log_activity(conn, user["full_name"], user["role"], f"أنشأ ملفاً جديداً في متصفح المشروع: {folder}/{filename}")
                conn.commit()
                self._send_json({"ok": True, "path": f"{folder}/{filename}"})
                return

            # Admin - Create User
            if path == "/api/admin/users":
                if user["role"] != "admin":
                    self._send_json({"error": "غير مصرح"}, 403)
                    return
                full_name = (body.get("full_name") or "").strip()
                email = (body.get("email") or "").strip().lower()
                password = body.get("password") or "123456"
                role = body.get("role", "student")
                department = (body.get("department") or "علوم الحاسوب").strip()
                if not full_name or not email or role not in ("student", "supervisor", "admin"):
                    self._send_json({"error": "بيانات الحساب غير مكتملة"}, 400)
                    return
                try:
                    conn.execute(
                        "INSERT INTO users (full_name, email, password_hash, role, department, created_at) VALUES (?, ?, ?, ?, ?, ?)",
                        (full_name, email, hash_password(password), role, department, datetime.now().strftime("%Y-%m-%d %H:%M:%S")),
                    )
                    log_activity(conn, user["full_name"], "admin", f"أنشأ حساباً جديداً: {full_name} ({role})")
                    conn.commit()
                    self._send_json({"ok": True})
                except Exception:
                    self._send_json({"error": "البريد الإلكتروني مسجل مسبقاً"}, 409)
                return

            # Admin - Delete User
            if path == "/api/admin/users/delete":
                if user["role"] != "admin":
                    self._send_json({"error": "غير مصرح"}, 403)
                    return
                uid = int(body.get("user_id", 0))
                if uid == user["id"]:
                    self._send_json({"error": "لا يمكنك حذف حسابك الحالي"}, 400)
                    return
                target = _row_to_dict(conn.execute("SELECT full_name FROM users WHERE id = ?", (uid,)).fetchone())
                conn.execute("DELETE FROM users WHERE id = ?", (uid,))
                if target:
                    log_activity(conn, user["full_name"], "admin", f"حذف الحساب: {target['full_name']}")
                conn.commit()
                self._send_json({"ok": True})
                return

            # Admin - Create Project
            if path == "/api/admin/projects":
                if user["role"] != "admin":
                    self._send_json({"error": "غير مصرح"}, 403)
                    return
                title = (body.get("title") or "").strip()
                description = (body.get("description") or "مشروع تخرج").strip()
                student_id = int(body.get("student_id", 0))
                supervisor_id = int(body.get("supervisor_id", 0)) if body.get("supervisor_id") else None
                deadline = (body.get("deadline") or "").strip()
                section_number = (body.get("section_number") or "").strip()
                if not title or not student_id or not deadline:
                    self._send_json({"error": "يرجى إدخال عنوان المشروع والطالب وموعد التسليم"}, 400)
                    return
                if len(deadline) == 10:
                    deadline += " 23:59:00"
                conn.execute(
                    """INSERT INTO projects (title, description, student_id, supervisor_id, deadline, section_number, status, created_at)
                       VALUES (?, ?, ?, ?, ?, ?, 'active', ?)""",
                    (title, description, student_id, supervisor_id, deadline, section_number, datetime.now().strftime("%Y-%m-%d %H:%M:%S")),
                )
                log_activity(conn, user["full_name"], "admin", f"أنشأ مشروعاً جديداً: {title}")
                conn.commit()
                self._send_json({"ok": True})
                return

            # Admin / Supervisor - Add Task
            if path == "/api/admin/tasks":
                if user["role"] not in ("admin", "supervisor"):
                    self._send_json({"error": "غير مصرح"}, 403)
                    return
                project_id = int(body.get("project_id", 0))
                title = (body.get("title") or "").strip()
                stage = (body.get("stage") or "التنفيذ").strip()
                priority = body.get("priority", "medium")
                deliverable = (body.get("deliverable") or "").strip()
                if not project_id or not title:
                    self._send_json({"error": "يرجى تحديد المشروع وعنوان المهمة"}, 400)
                    return
                conn.execute(
                    """INSERT INTO tasks (project_id, title, stage, description, status, priority, deliverable)
                       VALUES (?, ?, ?, '', 'pending', ?, ?)""",
                    (project_id, title, stage, priority, deliverable),
                )
                log_activity(conn, user["full_name"], user["role"], f"أضاف مهمة جديدة «{title}» للمشروع #{project_id}")
                conn.commit()
                self._send_json({"ok": True})
                return

            self._send_json({"error": "نقطة النهاية غير موجودة"}, 404)
        finally:
            conn.close()


def run_server():
    init_db()
    server = ThreadingHTTPServer(("0.0.0.0", PORT), GradTrackHandler)
    print("=" * 60)
    print(f"  GradTrack AI Server is running on: http://localhost:{PORT}")
    print("  Demo Accounts:")
    print("   - Student   : student@gradtrack.edu / student123")
    print("   - Supervisor: doctor@gradtrack.edu  / doctor123")
    print("   - Admin     : admin@gradtrack.edu   / admin123")
    print("=" * 60)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\nServer stopped.")
        server.server_close()


if __name__ == "__main__":
    run_server()


==================== database.py ====================

import sqlite3
import hashlib
import os
from datetime import datetime, timedelta

DB_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "gradtrack.db")


def hash_password(password: str) -> str:
    return hashlib.sha256(password.encode("utf-8")).hexdigest()


def get_connection() -> sqlite3.Connection:
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA foreign_keys = ON;")
    return conn


def init_db() -> None:
    conn = get_connection()
    cur = conn.cursor()

    cur.executescript(
        """
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            full_name TEXT NOT NULL,
            email TEXT NOT NULL UNIQUE,
            password_hash TEXT NOT NULL,
            role TEXT NOT NULL CHECK(role IN ('student', 'supervisor', 'admin')),
            department TEXT DEFAULT 'علوم الحاسوب',
            login_count INTEGER NOT NULL DEFAULT 0,
            created_at TEXT NOT NULL
        );

        CREATE TABLE IF NOT EXISTS sessions (
            token TEXT PRIMARY KEY,
            user_id INTEGER NOT NULL,
            created_at TEXT NOT NULL,
            FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
        );

        CREATE TABLE IF NOT EXISTS projects (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            description TEXT NOT NULL,
            student_id INTEGER NOT NULL,
            supervisor_id INTEGER,
            deadline TEXT NOT NULL,
            grade INTEGER DEFAULT NULL,
            section_number TEXT DEFAULT '',
            status TEXT DEFAULT 'active',
            created_at TEXT NOT NULL,
            FOREIGN KEY (student_id) REFERENCES users(id) ON DELETE CASCADE,
            FOREIGN KEY (supervisor_id) REFERENCES users(id) ON DELETE SET NULL
        );

        CREATE TABLE IF NOT EXISTS tasks (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            project_id INTEGER NOT NULL,
            title TEXT NOT NULL,
            stage TEXT NOT NULL,
            description TEXT DEFAULT '',
            status TEXT NOT NULL DEFAULT 'pending' CHECK(status IN ('pending', 'in_progress', 'completed')),
            priority TEXT NOT NULL DEFAULT 'medium' CHECK(priority IN ('low', 'medium', 'high')),
            deliverable TEXT DEFAULT '',
            due_date TEXT,
            completed_at TEXT DEFAULT NULL,
            FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE
        );

        CREATE TABLE IF NOT EXISTS supervisor_notes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            project_id INTEGER NOT NULL,
            supervisor_id INTEGER NOT NULL,
            note TEXT NOT NULL,
            rating INTEGER DEFAULT NULL,
            created_at TEXT NOT NULL,
            FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE,
            FOREIGN KEY (supervisor_id) REFERENCES users(id) ON DELETE CASCADE
        );

        CREATE TABLE IF NOT EXISTS activity_logs (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_name TEXT NOT NULL,
            role TEXT NOT NULL,
            action TEXT NOT NULL,
            created_at TEXT NOT NULL
        );
        """
    )

    # ترحيل تلقائي لقواعد البيانات القديمة
    user_cols = {r['name'] for r in conn.execute('PRAGMA table_info(users)').fetchall()}
    if 'login_count' not in user_cols:
        conn.execute("ALTER TABLE users ADD COLUMN login_count INTEGER NOT NULL DEFAULT 0")
    project_cols = {r['name'] for r in conn.execute('PRAGMA table_info(projects)').fetchall()}
    if 'section_number' not in project_cols:
        conn.execute("ALTER TABLE projects ADD COLUMN section_number TEXT DEFAULT ''")

    conn.commit()
    seed_data(conn)
    conn.close()


def log_activity(conn: sqlite3.Connection, user_name: str, role: str, action: str) -> None:
    conn.execute(
        "INSERT INTO activity_logs (user_name, role, action, created_at) VALUES (?, ?, ?, ?)",
        (user_name, role, action, datetime.now().strftime("%Y-%m-%d %H:%M:%S")),
    )


def seed_data(conn: sqlite3.Connection) -> None:
    existing = conn.execute("SELECT COUNT(*) AS c FROM users").fetchone()["c"]
    if existing > 0:
        return

    now = datetime.now()
    now_str = now.strftime("%Y-%m-%d %H:%M:%S")

    users_seed = [
        ("م.  تركي حدادي", "admin@gradtrack.edu", hash_password("admin123"), "admin", "إدارة النظام الأكاديمي", now_str),
        ("د. خالد الغامدي", "doctor@gradtrack.edu", hash_password("doctor123"), "supervisor", "هندسة البرمجيات والذكاء الاصطناعي", now_str),
        ("تركي علي حدادي ", "student@gradtrack.edu", hash_password("student123"), "student", "علوم الحاسوب", now_str),
        ("عمر علي", "omar@gradtrack.edu", hash_password("student123"), "student", "الذكاء الاصطناعي", now_str),
        ("لينا حسن", "lina@gradtrack.edu", hash_password("student123"), "student", "أمن المعلومات", now_str),
    ]

    conn.executemany(
        "INSERT INTO users (full_name, email, password_hash, role, department, created_at) VALUES (?, ?, ?, ?, ?, ?)",
        users_seed,
    )

    supervisor_id = conn.execute("SELECT id FROM users WHERE email = 'doctor@gradtrack.edu'").fetchone()["id"]
    ahmed_id = conn.execute("SELECT id FROM users WHERE email = 'student@gradtrack.edu'").fetchone()["id"]
    omar_id = conn.execute("SELECT id FROM users WHERE email = 'omar@gradtrack.edu'").fetchone()["id"]
    lina_id = conn.execute("SELECT id FROM users WHERE email = 'lina@gradtrack.edu'").fetchone()["id"]

    # Project 1: Ahmed (62.5% completed, 14 days remaining)
    p1_deadline = (now + timedelta(days=14, hours=6)).strftime("%Y-%m-%d %H:%M:%S")
    cur = conn.execute(
        """INSERT INTO projects (title, description, student_id, supervisor_id, deadline, grade, status, created_at)
           VALUES (?, ?, ?, ?, ?, ?, ?, ?)""",
        (
            "منصة ذكية لمتابعة مشاريع التخرج بالذكاء الاصطناعي",
            "نظام ويب متكامل لإدارة مشاريع التخرج مع لوحة مؤشرات تفاعلية، وكيل ذكاء اصطناعي، شات بوت، متصفح ملفات، ومؤثرات WebGL Shader.",
            ahmed_id,
            supervisor_id,
            p1_deadline,
            88,
            "active",
            now_str,
        ),
    )
    p1_id = cur.lastrowid

    p1_tasks = [
        (p1_id, "إعداد مقترح المشروع وخطة العمل", "التحليل والتخطيط", "تحديد المشكلة والأهداف والجدول الزمني.", "completed", "high", "01_Proposal/project_proposal.md", (now - timedelta(days=20)).strftime("%Y-%m-%d"), (now - timedelta(days=21)).strftime("%Y-%m-%d %H:%M")),
        (p1_id, "تصميم معمارية النظام وقاعدة البيانات", "التصميم", "إعداد مخطط ERD وتدفق البيانات.", "completed", "high", "02_Design/database_schema.sql", (now - timedelta(days=12)).strftime("%Y-%m-%d"), (now - timedelta(days=13)).strftime("%Y-%m-%d %H:%M")),
        (p1_id, "بناء نظام الحسابات والصلاحيات الثلاثية", "التنفيذ", "تطوير واجهات وخادم تسجيل الدخول للطالب والمشرف والأدمن.", "completed", "high", "03_Implementation/main_controller.py", (now - timedelta(days=6)).strftime("%Y-%m-%d"), (now - timedelta(days=7)).strftime("%Y-%m-%d %H:%M")),
        (p1_id, "تطوير لوحة بيانات الطالب والرسوم البيانية", "التنفيذ", "عرض نسبة التقدم والمهام المنجزة والعداد التنازلي.", "completed", "medium", "static/js/charts.js", (now - timedelta(days=3)).strftime("%Y-%m-%d"), (now - timedelta(days=3)).strftime("%Y-%m-%d %H:%M")),
        (p1_id, "دمج المؤثر البصري WebGL GLSL Shader", "التنفيذ", "برمجة شادر تفاعلي يستجيب لحالة التقدم وحركة المؤشر.", "completed", "medium", "03_Implementation/visualizer.glsl", (now - timedelta(days=1)).strftime("%Y-%m-%d"), (now - timedelta(days=1)).strftime("%Y-%m-%d %H:%M")),
        (p1_id, "ربط وكيل الذكاء الاصطناعي والشات بوت", "التنفيذ", "تحليل حالة الطالب تلقائياً وتوليد التوصيات الذكية.", "in_progress", "high", "ai_engine.py", (now + timedelta(days=4)).strftime("%Y-%m-%d"), None),
        (p1_id, "اختبار النظام وتوثيق النتائج", "الاختبار", "تنفيذ اختبارات الأداء والتكامل وتوثيق الأخطاء.", "pending", "medium", "04_Testing_Report/test_results.md", (now + timedelta(days=9)).strftime("%Y-%m-%d"), None),
        (p1_id, "إعداد العرض النهائي والتقرير الأكاديمي", "التسليم النهائي", "مراجعة التقرير النهائي وتجهيز شرائح المناقشة.", "pending", "high", "Final_Presentation.pdf", (now + timedelta(days=13)).strftime("%Y-%m-%d"), None),
    ]
    conn.executemany(
        """INSERT INTO tasks (project_id, title, stage, description, status, priority, deliverable, due_date, completed_at)
           VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)""",
        p1_tasks,
    )

    # Project 2: Omar (0% completed - demonstrates "لم ينجز شيئاً بعد" & urgent AI alerts!)
    p2_deadline = (now + timedelta(days=5, hours=12)).strftime("%Y-%m-%d %H:%M:%S")
    cur = conn.execute(
        """INSERT INTO projects (title, description, student_id, supervisor_id, deadline, grade, status, created_at)
           VALUES (?, ?, ?, ?, ?, ?, ?, ?)""",
        (
            "منصة تحليل الصور الطبية بالرؤية الحاسوبية",
            "تطبيق ذكي لمساعدة الأطباء في قراءة صور الأشعة باستخدام نماذج التعلم العميق.",
            omar_id,
            supervisor_id,
            p2_deadline,
            None,
            "at_risk",
            now_str,
        ),
    )
    p2_id = cur.lastrowid

    p2_tasks = [
        (p2_id, "تسليم مقترح المشروع المعتمد", "التحليل والتخطيط", "صياغة أهداف المشروع ومجموعة البيانات.", "in_progress", "high", "proposal_v1.pdf", (now - timedelta(days=2)).strftime("%Y-%m-%d"), None),
        (p2_id, "تجهيز وتنظيف مجموعة البيانات الطبية", "التصميم", "تجميع الصور وتقسيمها للتدريب والاختبار.", "pending", "high", "dataset_pipeline.py", (now + timedelta(days=1)).strftime("%Y-%m-%d"), None),
        (p2_id, "تدريب نموذج التصنيف الأولي", "التنفيذ", "بناء شبكة CNN وقياس الدقة الأولية.", "pending", "high", "train_model.py", (now + timedelta(days=3)).strftime("%Y-%m-%d"), None),
        (p2_id, "بناء واجهة الويب لعرض النتائج", "التنفيذ", "تطوير واجهة رفع الصور وعرض التشخيص.", "pending", "medium", "web_ui/", (now + timedelta(days=4)).strftime("%Y-%m-%d"), None),
        (p2_id, "اختبار الدقة وتوثيق التقرير", "التسليم النهائي", "إعداد تقرير النتائج النهائي.", "pending", "medium", "final_report.pdf", (now + timedelta(days=5)).strftime("%Y-%m-%d"), None),
    ]
    conn.executemany(
        """INSERT INTO tasks (project_id, title, stage, description, status, priority, deliverable, due_date, completed_at)
           VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)""",
        p2_tasks,
    )

    # Project 3: Lina (83.3% completed - ahead of schedule)
    p3_deadline = (now + timedelta(days=20, hours=3)).strftime("%Y-%m-%d %H:%M:%S")
    cur = conn.execute(
        """INSERT INTO projects (title, description, student_id, supervisor_id, deadline, grade, status, created_at)
           VALUES (?, ?, ?, ?, ?, ?, ?, ?)""",
        (
            "نظام تتبع سلاسل الإمداد بتقنية البلوكتشين",
            "منصة لا مركزية لتوثيق حركة المنتجات الغذائية والدوائية والتحقق من مصدرها.",
            lina_id,
            supervisor_id,
            p3_deadline,
            95,
            "active",
            now_str,
        ),
    )
    p3_id = cur.lastrowid

    p3_tasks = [
        (p3_id, "تحليل المتطلبات والعقود الذكية", "التحليل والتخطيط", "تحديد أطراف السلسلة وصلاحياتها.", "completed", "high", "requirements.md", (now - timedelta(days=25)).strftime("%Y-%m-%d"), (now - timedelta(days=26)).strftime("%Y-%m-%d %H:%M")),
        (p3_id, "تصميم بنية العقد الذكي", "التصميم", "كتابة مواصفات العقود الذكية.", "completed", "high", "smart_contract_spec.md", (now - timedelta(days=18)).strftime("%Y-%m-%d"), (now - timedelta(days=19)).strftime("%Y-%m-%d %H:%M")),
        (p3_id, "تطوير العقد الذكي واختباره محلياً", "التنفيذ", "برمجة دوال التتبع والتحقق.", "completed", "high", "SupplyChain.sol", (now - timedelta(days=10)).strftime("%Y-%m-%d"), (now - timedelta(days=11)).strftime("%Y-%m-%d %H:%M")),
        (p3_id, "بناء لوحة تحكم التتبع ورموز QR", "التنفيذ", "واجهة مسح الرمز وعرض سجل المنتج.", "completed", "medium", "qr_dashboard.js", (now - timedelta(days=5)).strftime("%Y-%m-%d"), (now - timedelta(days=5)).strftime("%Y-%m-%d %H:%M")),
        (p3_id, "اختبارات الأمان والأداء", "الاختبار", "فحص الثغرات الشائعة واختبار الضغط.", "completed", "high", "security_audit.md", (now - timedelta(days=1)).strftime("%Y-%m-%d"), (now - timedelta(days=1)).strftime("%Y-%m-%d %H:%M")),
        (p3_id, "المراجعة النهائية وتجهيز المناقشة", "التسليم النهائي", "تسليم النسخة النهائية للتقرير.", "in_progress", "medium", "thesis_final.pdf", (now + timedelta(days=15)).strftime("%Y-%m-%d"), None),
    ]
    conn.executemany(
        """INSERT INTO tasks (project_id, title, stage, description, status, priority, deliverable, due_date, completed_at)
           VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)""",
        p3_tasks,
    )

    # Seed supervisor notes
    notes_seed = [
        (p1_id, supervisor_id, "عمل ممتاز يا أحمد في تصميم المعمارية ومؤثر الـ Shader. ركّز هذا الأسبوع على إنهاء ربط الوكيل الذكي واختبارات التكامل.", 88, (now - timedelta(days=2)).strftime("%Y-%m-%d %H:%M")),
        (p2_id, supervisor_id, "تنبيه عاجل يا عمر: لم يتم إنجاز أي مهمة حتى الآن وموعد التسليم يقترب. يرجى التواصل معي خلال 24 ساعة لوضع خطة إنقاذ.", None, (now - timedelta(days=1)).strftime("%Y-%m-%d %H:%M")),
        (p3_id, supervisor_id, "تقدم متميز جداً يا لينا! التوثيق واختبارات الأمان مكتملة بجودة عالية، أنتِ جاهزة تقريباً للمناقشة.", 95, (now - timedelta(hours=12)).strftime("%Y-%m-%d %H:%M")),
    ]
    conn.executemany(
        "INSERT INTO supervisor_notes (project_id, supervisor_id, note, rating, created_at) VALUES (?, ?, ?, ?, ?)",
        notes_seed,
    )

    # Seed activity logs
    log_activity(conn, "م. سارة المنصور", "admin", "تهيئة النظام وربط المشاريع التجريبية بالمشرف د. خالد العتيبي")
    log_activity(conn, "أحمد محمد", "student", "أنجز مهمة: دمج المؤثر البصري WebGL GLSL Shader")
    log_activity(conn, "د. خالد العتيبي", "supervisor", "أضاف ملاحظة وتقييم (88/100) لمشروع الطالب أحمد محمد")
    log_activity(conn, "لينا حسن", "student", "أنجزت مهمة: اختبارات الأمان والأداء")

    conn.commit()


==================== run.bat ====================

@echo off
chcp 65001 >nul
echo ===================================================
echo   GradTrack AI - Starting Local Server...
echo   Open: http://localhost:8080
echo ===================================================
python app.py
pause


==================== run.sh ====================

#!/usr/bin/env bash
echo "==================================================="
echo "  GradTrack AI - Starting Local Server..."
echo "  Open: http://localhost:8080"
echo "==================================================="
python3 app.py


==================== sample_project_files/01_Proposal/project_proposal.md ====================

# مقترح مشروع التخرج — GradTrack AI

## 1. ملخص المشروع
يهدف المشروع إلى تطوير منصة ويب ذكية لإدارة ومتابعة مشاريع التخرج الجامعية، تجمع بين لوحات البيانات التحليلية، وكيل ذكاء اصطناعي (AI Agent) لرصد التأخر واقتراح الخطوات التالية، شات بوت تفاعلي، متصفح مدمج لهيكل المشروع، ومؤثرات رسومية تفاعلية بتقنية WebGL / GLSL Shader.

## 2. مشكلة البحث
يعاني طلاب مشاريع التخرج والمشرفون الأكاديميون من صعوبة تتبع الإنجاز الفعلي لحظياً، مما يؤدي إلى تراكم المهام قبل موعد المناقشة النهائية وغياب مؤشر واضح يبيّن هل أنجز الطالب تقدماً حقيقياً أم لا.

## 3. أهداف النظام
- توفير لوحة بيانات واضحة لكل طالب تعرض نسبة الإنجاز والمهام المنجزة والوقت المتبقي.
- تمكين المشرف الأكاديمي من متابعة جميع طلابه وإضافة الملاحظات والتقييمات.
- بناء وكيل ذكي يحلل البيانات تلقائياً ويطلق تنبيهات مبكرة عند التأخر.


==================== sample_project_files/02_Design/database_schema.sql ====================

-- مخطط قاعدة البيانات العلائقية لمشروع GradTrack AI
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    full_name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL CHECK(role IN ('student', 'supervisor', 'admin')),
    department TEXT DEFAULT 'علوم الحاسوب',
    created_at TEXT NOT NULL
);

CREATE TABLE projects (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    student_id INTEGER NOT NULL REFERENCES users(id),
    supervisor_id INTEGER REFERENCES users(id),
    deadline TEXT NOT NULL,
    grade INTEGER,
    status TEXT DEFAULT 'active'
);

CREATE TABLE tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    project_id INTEGER NOT NULL REFERENCES projects(id),
    title TEXT NOT NULL,
    stage TEXT NOT NULL,
    status TEXT DEFAULT 'pending',
    priority TEXT DEFAULT 'medium',
    deliverable TEXT
);


==================== sample_project_files/02_Design/system_architecture.md ====================

# معمارية النظام (System Architecture)

## الطبقات الأساسية
1. **طبقة العرض (Frontend Layer):**
   - HTML5 / CSS3 (تصميم RTL عربي متجاوب بنمط Glassmorphism)
   - JavaScript معياري (Vanilla ES6+)
   - محرك رسوميات WebGL 1.0 / GLSL Fragment Shaders
   - محرك رسوم بيانية Canvas 2D

2. **طبقة الخدمات والذكاء الاصطناعي (Backend & AI Layer):**
   - خادم Python REST API متعدد الخيوط (`ThreadingHTTPServer`)
   - نظام توثيق الجلسات بالرموز (`Bearer Token`) وصلاحيات ثلاثية (RBAC)
   - محرك وكيل الذكاء الاصطناعي (`ai_engine.py`) لتحليل المخاطر واقتراح الخطوة التالية

3. **طبقة البيانات (Data Layer):**
   - قاعدة بيانات SQLite علائقية تضم جداول: `users`, `sessions`, `projects`, `tasks`, `supervisor_notes`, `activity_logs`.


==================== sample_project_files/03_Implementation/main_controller.py ====================

"""
وحدة التحكم الرئيسية لمشروع التخرج — مثال برمجي يستعرضه متصفح المشروع
"""
from datetime import datetime


def evaluate_student_velocity(completed_tasks: int, total_tasks: int, days_left: float) -> dict:
    if total_tasks <= 0:
        return {"progress": 0.0, "status": "no_tasks"}
    progress = round((completed_tasks / total_tasks) * 100, 1)
    remaining = total_tasks - completed_tasks
    pace = round(days_left / remaining, 2) if remaining > 0 else 0.0
    return {
        "timestamp": datetime.now().isoformat(timespec="seconds"),
        "progress_percent": progress,
        "has_started": completed_tasks > 0,
        "recommended_days_per_task": pace,
    }


if __name__ == "__main__":
    print(evaluate_student_velocity(5, 8, 14.0))


==================== sample_project_files/03_Implementation/visualizer.glsl ====================

// Neural Aurora Fragment Shader (GLSL ES 1.00)
// يتفاعل مع نسبة إنجاز المشروع (u_progress) وحركة المؤشر (u_mouse)
precision mediump float;

uniform vec2 u_resolution;
uniform float u_time;
uniform vec2 u_mouse;
uniform float u_progress; // 0.0 -> 1.0

void main() {
    vec2 uv = (gl_FragCoord.xy - 0.5 * u_resolution.xy) / min(u_resolution.x, u_resolution.y);
    vec2 m = (u_mouse - 0.5) * 0.6;
    float t = u_time * 0.45;

    float wave = sin(uv.x * 4.0 + t + m.x * 3.0) * cos(uv.y * 3.5 - t * 0.8 + m.y * 3.0);
    float glow = 0.08 / (abs(uv.y + wave * 0.25) + 0.09);

    vec3 lowColor = vec3(0.95, 0.30, 0.42);   // أحمر/وردي عند انخفاض الإنجاز
    vec3 highColor = vec3(0.10, 0.85, 0.68);  // فيروزي/زمردي عند ارتفاع الإنجاز
    vec3 accent = mix(lowColor, highColor, clamp(u_progress, 0.0, 1.0));

    vec3 col = vec3(0.04, 0.06, 0.13) + accent * glow * 0.55;
    gl_FragColor = vec4(col, 1.0);
}


==================== sample_project_files/04_Testing_Report/test_results.md ====================

# تقرير نتائج الاختبارات الأولية

| الاختبار | النتيجة | زمن الاستجابة |
|---|---|---|
| تسجيل الدخول للحسابات الثلاثة (RBAC) | ناجح ✅ | 12ms |
| حساب نسبة التقدم والعداد التنازلي | ناجح ✅ | 4ms |
| تحليل وكيل الذكاء الاصطناعي (AI Agent) | ناجح ✅ | 8ms |
| استجابة الشات بوت ببيانات المشروع | ناجح ✅ | 6ms |
| تشغيل WebGL GLSL Shader بسرعة 60 FPS | ناجح ✅ | 16.6ms/frame |
| استعراض وإنشاء ملفات عبر Project Browser | ناجح ✅ | 9ms |


==================== static/css/style.css ====================

:root {
  --bg-dark: #070b14;
  --surface: rgba(15, 23, 42, 0.78);
  --surface-solid: #0f172a;
  --surface-hover: rgba(30, 41, 59, 0.85);
  --border: rgba(148, 163, 184, 0.16);
  --text-main: #f1f5f9;
  --text-muted: #94a3b8;
  --primary: #38bdf8;
  --primary-dark: #0284c7;
  --accent: #10b981;
  --warning: #f59e0b;
  --danger: #f43f5e;
  --purple: #a78bfa;
  --radius: 16px;
  --radius-sm: 10px;
  --shadow: 0 14px 36px rgba(0, 0, 0, 0.35);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: "Tajawal", "Cairo", "Segoe UI", Tahoma, sans-serif;
  background: var(--bg-dark);
  color: var(--text-main);
  min-height: 100vh;
  overflow-x: hidden;
  line-height: 1.65;
}

#bgShaderCanvas {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  z-index: 0;
  pointer-events: none;
  opacity: 0.72;
}

.hidden {
  display: none !important;
}

/* ---------------- Login Screen ---------------- */
.login-screen {
  position: relative;
  z-index: 2;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
}

.login-card {
  width: 100%;
  max-width: 480px;
  background: rgba(12, 19, 34, 0.86);
  backdrop-filter: blur(18px);
  border: 1px solid var(--border);
  border-radius: 22px;
  padding: 34px 30px;
  box-shadow: var(--shadow);
}

.brand-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(56, 189, 248, 0.14);
  color: var(--primary);
  border: 1px solid rgba(56, 189, 248, 0.3);
  padding: 5px 14px;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 700;
  margin-bottom: 14px;
}

.login-card h1 {
  font-size: 1.75rem;
  margin-bottom: 6px;
}

.login-card p.subtitle {
  color: var(--text-muted);
  font-size: 0.94rem;
  margin-bottom: 22px;
}

.form-group {
  margin-bottom: 14px;
}

.form-group label {
  display: block;
  font-size: 0.88rem;
  color: #cbd5e1;
  margin-bottom: 6px;
  font-weight: 600;
}

input, select, textarea {
  width: 100%;
  background: rgba(15, 23, 42, 0.85);
  border: 1px solid var(--border);
  color: var(--text-main);
  padding: 11px 14px;
  border-radius: var(--radius-sm);
  font-family: inherit;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

input:focus, select:focus, textarea:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.16);
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border: none;
  border-radius: var(--radius-sm);
  padding: 10px 18px;
  font-family: inherit;
  font-size: 0.94rem;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.14s ease, opacity 0.2s, background 0.2s;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background: linear-gradient(135deg, #0284c7, #0ea5e9);
  color: #fff;
}

.btn-accent {
  background: linear-gradient(135deg, #059669, #10b981);
  color: #fff;
}

.btn-danger {
  background: rgba(244, 63, 94, 0.16);
  color: #fda4af;
  border: 1px solid rgba(244, 63, 94, 0.35);
}

.btn-ghost {
  background: rgba(148, 163, 184, 0.12);
  color: var(--text-main);
  border: 1px solid var(--border);
}

.btn-block {
  width: 100%;
}

.btn-sm {
  padding: 6px 12px;
  font-size: 0.82rem;
}

.demo-box {
  margin-top: 22px;
  padding-top: 18px;
  border-top: 1px solid var(--border);
}

.demo-box h3 {
  font-size: 0.88rem;
  color: var(--text-muted);
  margin-bottom: 10px;
}

.demo-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}

.demo-btn {
  background: rgba(30, 41, 59, 0.75);
  border: 1px solid var(--border);
  color: var(--text-main);
  padding: 9px 10px;
  border-radius: var(--radius-sm);
  cursor: pointer;
  text-align: right;
  font-family: inherit;
  transition: border-color 0.2s, background 0.2s;
}

.demo-btn:hover {
  border-color: var(--primary);
  background: rgba(56, 189, 248, 0.12);
}

.demo-btn strong {
  display: block;
  font-size: 0.85rem;
}

.demo-btn span {
  font-size: 0.74rem;
  color: var(--text-muted);
}

.error-msg {
  background: rgba(244, 63, 94, 0.15);
  border: 1px solid rgba(244, 63, 94, 0.4);
  color: #fecdd3;
  padding: 10px 12px;
  border-radius: var(--radius-sm);
  font-size: 0.88rem;
  margin-bottom: 12px;
}

/* ---------------- App Shell ---------------- */
.app-shell {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: 260px 1fr;
  min-height: 100vh;
}

.sidebar {
  background: rgba(9, 14, 26, 0.88);
  backdrop-filter: blur(18px);
  border-left: 1px solid var(--border);
  padding: 22px 16px;
  display: flex;
  flex-direction: column;
  gap: 18px;
  position: sticky;
  top: 0;
  height: 100vh;
}

.sidebar-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 4px 8px;
}

.logo-icon {
  width: 38px;
  height: 38px;
  border-radius: 11px;
  background: linear-gradient(135deg, #0ea5e9, #10b981);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 900;
  font-size: 1.1rem;
  color: #04101d;
}

.sidebar-logo h2 {
  font-size: 1.15rem;
  line-height: 1.2;
}

.sidebar-logo small {
  color: var(--text-muted);
  font-size: 0.76rem;
}

.user-pill {
  background: rgba(30, 41, 59, 0.65);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 12px;
}

.user-pill .name {
  font-weight: 700;
  font-size: 0.96rem;
}

.user-pill .role-badge {
  display: inline-block;
  margin-top: 4px;
  font-size: 0.76rem;
  padding: 2px 9px;
  border-radius: 999px;
  font-weight: 700;
}

.role-student { background: rgba(56, 189, 248, 0.16); color: #7dd3fc; }
.role-supervisor { background: rgba(167, 139, 250, 0.18); color: #c4b5fd; }
.role-admin { background: rgba(16, 185, 129, 0.18); color: #6ee7b7; }

.nav-menu {
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 11px 14px;
  border-radius: var(--radius-sm);
  background: transparent;
  border: 1px solid transparent;
  color: #cbd5e1;
  font-family: inherit;
  font-size: 0.94rem;
  font-weight: 600;
  cursor: pointer;
  text-align: right;
  transition: all 0.18s;
}

.nav-item:hover {
  background: rgba(30, 41, 59, 0.65);
  color: #fff;
}

.nav-item.active {
  background: rgba(56, 189, 248, 0.16);
  border-color: rgba(56, 189, 248, 0.35);
  color: #7dd3fc;
}

.main-content {
  padding: 26px 28px 90px;
  max-width: 1360px;
  width: 100%;
  margin: 0 auto;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 14px;
  margin-bottom: 22px;
}

.topbar h1 {
  font-size: 1.55rem;
}

.topbar p {
  color: var(--text-muted);
  font-size: 0.92rem;
}

/* ---------------- Cards & Grids ---------------- */
.card {
  background: var(--surface);
  backdrop-filter: blur(16px);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 20px;
  box-shadow: var(--shadow);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 14px;
}

.card-header h3 {
  font-size: 1.06rem;
}

.grid-4 {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 16px;
  margin-bottom: 18px;
}

.grid-2 {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
  gap: 18px;
  margin-bottom: 18px;
}

.kpi-card {
  background: var(--surface);
  backdrop-filter: blur(14px);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 18px;
}

.kpi-card .label {
  font-size: 0.84rem;
  color: var(--text-muted);
  margin-bottom: 6px;
}

.kpi-card .value {
  font-size: 1.7rem;
  font-weight: 800;
}

.kpi-card .sub {
  font-size: 0.8rem;
  color: var(--text-muted);
  margin-top: 4px;
}

/* Achievement Banner */
.achievement-banner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
  padding: 18px 22px;
  border-radius: var(--radius);
  margin-bottom: 18px;
  border: 1px solid var(--border);
}

.achievement-banner.yes {
  background: linear-gradient(135deg, rgba(16, 185, 129, 0.18), rgba(14, 165, 233, 0.14));
  border-color: rgba(16, 185, 129, 0.4);
}

.achievement-banner.no {
  background: linear-gradient(135deg, rgba(244, 63, 94, 0.2), rgba(245, 158, 11, 0.14));
  border-color: rgba(244, 63, 94, 0.45);
}

.countdown-box {
  display: flex;
  gap: 10px;
  direction: ltr;
}

.cd-unit {
  background: rgba(7, 11, 20, 0.72);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 8px 12px;
  min-width: 64px;
  text-align: center;
}

.cd-unit .num {
  font-size: 1.35rem;
  font-weight: 800;
  color: var(--primary);
  display: block;
}

.cd-unit .lbl {
  font-size: 0.72rem;
  color: var(--text-muted);
}

/* Progress Bar */
.progress-track {
  width: 100%;
  height: 10px;
  background: rgba(148, 163, 184, 0.16);
  border-radius: 999px;
  overflow: hidden;
  margin: 8px 0;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #0ea5e9, #10b981);
  border-radius: 999px;
  transition: width 0.45s ease;
}

/* Badges */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 3px 10px;
  border-radius: 999px;
  font-size: 0.76rem;
  font-weight: 700;
}

.badge-success, .badge-excellent, .badge-completed { background: rgba(16, 185, 129, 0.18); color: #6ee7b7; }
.badge-info, .badge-good, .badge-in_progress { background: rgba(56, 189, 248, 0.18); color: #7dd3fc; }
.badge-warning, .badge-pending { background: rgba(245, 158, 11, 0.18); color: #fcd34d; }
.badge-critical, .badge-danger { background: rgba(244, 63, 94, 0.2); color: #fda4af; }

/* Tables */
.table-wrap {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.9rem;
}

th, td {
  padding: 12px 10px;
  border-bottom: 1px solid var(--border);
  text-align: right;
}

th {
  color: var(--text-muted);
  font-weight: 700;
  font-size: 0.83rem;
}

tr:hover td {
  background: rgba(30, 41, 59, 0.35);
}

/* Alerts & AI Cards */
.alert-item {
  padding: 12px 14px;
  border-radius: var(--radius-sm);
  margin-bottom: 10px;
  border-right: 4px solid var(--primary);
  background: rgba(15, 23, 42, 0.65);
}

.alert-item.critical { border-right-color: var(--danger); background: rgba(244, 63, 94, 0.1); }
.alert-item.warning { border-right-color: var(--warning); background: rgba(245, 158, 11, 0.1); }
.alert-item.success { border-right-color: var(--accent); background: rgba(16, 185, 129, 0.1); }

/* Project Browser */
.browser-grid {
  display: grid;
  grid-template-columns: 290px 1fr;
  gap: 16px;
}

.file-tree {
  max-height: 460px;
  overflow-y: auto;
  font-size: 0.9rem;
}

.tree-folder {
  font-weight: 700;
  color: #7dd3fc;
  margin-top: 8px;
  padding: 4px 6px;
}

.tree-file {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 6px 12px 6px 8px;
  margin-right: 12px;
  border-radius: 8px;
  cursor: pointer;
  color: #e2e8f0;
  transition: background 0.15s;
}

.tree-file:hover, .tree-file.active {
  background: rgba(56, 189, 248, 0.18);
  color: #fff;
}

.code-viewer {
  background: #060a12;
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 16px;
  font-family: "Fira Code", "Cascadia Code", Consolas, monospace;
  font-size: 0.85rem;
  color: #e2e8f0;
  white-space: pre-wrap;
  direction: ltr;
  text-align: left;
  max-height: 440px;
  overflow: auto;
  line-height: 1.55;
}

/* Shader Studio */
.shader-canvas-wrap {
  position: relative;
  border-radius: var(--radius);
  overflow: hidden;
  border: 1px solid var(--border);
  height: 300px;
  margin-bottom: 14px;
}

#studioShaderCanvas {
  width: 100%;
  height: 100%;
  display: block;
}

.shader-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
  gap: 12px;
  margin-bottom: 14px;
}

/* Floating Chatbot */
.chat-fab {
  position: fixed;
  bottom: 24px;
  left: 24px;
  z-index: 40;
  background: linear-gradient(135deg, #0284c7, #10b981);
  color: #fff;
  border: none;
  border-radius: 999px;
  padding: 13px 20px;
  font-family: inherit;
  font-weight: 800;
  font-size: 0.95rem;
  cursor: pointer;
  box-shadow: 0 10px 28px rgba(14, 165, 233, 0.4);
  display: flex;
  align-items: center;
  gap: 8px;
}

.chat-drawer {
  position: fixed;
  bottom: 84px;
  left: 24px;
  width: 375px;
  max-width: calc(100vw - 32px);
  height: 500px;
  max-height: calc(100vh - 110px);
  z-index: 45;
  background: rgba(10, 16, 30, 0.96);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(56, 189, 248, 0.35);
  border-radius: 18px;
  box-shadow: var(--shadow);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.chat-header {
  padding: 14px 16px;
  background: rgba(14, 165, 233, 0.14);
  border-bottom: 1px solid var(--border);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.chat-messages {
  flex: 1;
  padding: 14px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.chat-msg {
  max-width: 88%;
  padding: 10px 13px;
  border-radius: 14px;
  font-size: 0.88rem;
  white-space: pre-wrap;
}

.chat-msg.bot {
  align-self: flex-start;
  background: rgba(30, 41, 59, 0.9);
  border: 1px solid var(--border);
}

.chat-msg.user {
  align-self: flex-end;
  background: linear-gradient(135deg, #0284c7, #0ea5e9);
  color: #fff;
}

.chat-suggestions {
  padding: 8px 12px;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  border-top: 1px solid var(--border);
}

.chip-btn {
  background: rgba(56, 189, 248, 0.12);
  border: 1px solid rgba(56, 189, 248, 0.3);
  color: #bae6fd;
  border-radius: 999px;
  padding: 4px 10px;
  font-size: 0.76rem;
  font-family: inherit;
  cursor: pointer;
}

.chat-input-bar {
  display: flex;
  gap: 8px;
  padding: 10px 12px;
  border-top: 1px solid var(--border);
}

.toast {
  position: fixed;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: #0f172a;
  border: 1px solid var(--accent);
  color: #ecfdf5;
  padding: 10px 20px;
  border-radius: 999px;
  z-index: 60;
  font-weight: 700;
  box-shadow: var(--shadow);
}

@media (max-width: 900px) {
  .app-shell {
    grid-template-columns: 1fr;
  }
  .sidebar {
    position: relative;
    height: auto;
    border-left: none;
    border-bottom: 1px solid var(--border);
  }
  .browser-grid {
    grid-template-columns: 1fr;
  }
}


==================== static/index.html ====================

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GradTrack AI — منصة إدارة مشاريع التخرج بالذكاء الاصطناعي</title>
  <link rel="stylesheet" href="/css/style.css" />
</head>
<body>
  <!-- خلفية WebGL GLSL Shader تفاعلية -->
  <canvas id="bgShaderCanvas"></canvas>

  <!-- إشعار Toast -->
  <div id="toast" class="toast hidden"></div>

  <!-- ================= شاشة تسجيل الدخول ================= -->
  <section id="loginView" class="login-screen">
    <div class="login-card">
      <div class="brand-badge">⚡ GradTrack AI • WebGL + AI Agent</div>
      <h1>منصة متابعة مشاريع التخرج</h1>
      <p class="subtitle">نظام متكامل لثلاثة حسابات (طالب، مشرف، أدمن) مع وكيل ذكاء اصطناعي، شات بوت، متصفح مشروع، ومؤثر WebGL Shader.</p>

      <div id="loginError" class="error-msg hidden"></div>

      <form id="loginForm">
        <div class="form-group">
          <label for="loginEmail">البريد الإلكتروني</label>
          <input id="loginEmail" type="email" required placeholder="student@gradtrack.edu" />
        </div>
        <div class="form-group">
          <label for="loginPassword">كلمة المرور</label>
          <input id="loginPassword" type="password" required placeholder="••••••••" />
        </div>
        <button type="submit" class="btn btn-primary btn-block">تسجيل الدخول</button>
      </form>

      <div class="demo-box">
        <h3>دخول سريع بالحسابات التجريبية الجاهزة (Seed Data):</h3>
        <div class="demo-grid">
          <button type="button" class="demo-btn" data-email="student@gradtrack.edu" data-pass="student123">
            <strong>🎓 طالب (تركي علي حدادي)</strong>
            <span>أنجز 5/8 مهام • 62.5%</span>
          </button>
          <button type="button" class="demo-btn" data-email="omar@gradtrack.edu" data-pass="student123">
            <strong>⚠️ طالب (عمر علي)</strong>
            <span>لم ينجز شيئاً بعد • 0%</span>
          </button>
          <button type="button" class="demo-btn" data-email="doctor@gradtrack.edu" data-pass="doctor123">
            <strong>👨‍🏫 مشرف (د. خالد مسفر الغامدي)</strong>
            <span>متابعة الطلاب والتقييم</span>
          </button>
          <button type="button" class="demo-btn" data-email="admin@gradtrack.edu" data-pass="admin123">
            <strong>🛡️👨‍🏫 أدمن (د.خالد الغامدي)</strong>
            <span>إدارة النظام بالكامل</span>
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= واجهة التطبيق الرئيسية ================= -->
  <div id="appShell" class="app-shell hidden">
    <aside class="sidebar">
      <div class="sidebar-logo">
        <div class="logo-icon">G</div>
        <div>
          <h2>GradTrack AI</h2>
          <small>نظام مشاريع التخرج الذكي</small>
        </div>
      </div>

      <div class="user-pill">
        <div class="name" id="sidebarUserName">—</div>
        <div style="font-size:0.78rem; color:var(--text-muted);" id="sidebarUserDept">—</div>
        <span class="role-badge" id="sidebarUserRole">—</span>
      </div>

      <nav class="nav-menu" id="navMenu"></nav>

      <button id="logoutBtn" class="btn btn-danger btn-block">تسجيل الخروج</button>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div>
          <h1 id="pageTitle">لوحة البيانات</h1>
          <p id="pageSubtitle">مرحباً بك في منصة متابعة المشروع</p>
        </div>
        <div style="display:flex; gap:10px; flex-wrap:wrap;">
          <button id="refreshBtn" class="btn btn-ghost btn-sm">🔄 تحديث البيانات</button>
          <button id="openChatTopBtn" class="btn btn-primary btn-sm">💬 فتح الشات بوت</button>
        </div>
      </header>

      <!-- 1) لوحة بيانات الطالب -->
      <section id="viewStudentDashboard" class="view-section hidden"></section>

      <!-- 2) لوحة متابعة المشرف / الدكتور -->
      <section id="viewSupervisorDashboard" class="view-section hidden"></section>

      <!-- 3) لوحة تحكم الأدمن -->
      <section id="viewAdminDashboard" class="view-section hidden"></section>

      <!-- 4) مركز وكيل الذكاء الاصطناعي (AI Agent) -->
      <section id="viewAIAgent" class="view-section hidden"></section>

      <!-- 5) متصفح المشروع + مختبر WebGL Shader -->
      <section id="viewProjectBrowser" class="view-section hidden">
        <div class="grid-2" style="grid-template-columns: 1fr;">
          <!-- متصفح الملفات -->
          <div class="card">
            <div class="card-header">
              <h3>🗂️ متصفح هيكل المشروع والملفات (Project Browser)</h3>
              <button id="toggleNewFileBtn" class="btn btn-accent btn-sm">➕ إنشاء ملف مخرج جديد</button>
            </div>

            <form id="newFileForm" class="hidden" style="margin-bottom:16px; padding:14px; background:rgba(15,23,42,0.8); border:1px solid var(--border); border-radius:12px;">
              <div class="grid-2" style="margin-bottom:10px;">
                <div class="form-group" style="margin-bottom:0;">
                  <label>المجلد / المرحلة</label>
                  <select id="newFileFolder">
                    <option value="01_Proposal">01_Proposal (المقترح)</option>
                    <option value="02_Design">02_Design (التصميم)</option>
                    <option value="03_Implementation" selected>03_Implementation (التنفيذ)</option>
                    <option value="04_Testing_Report">04_Testing_Report (الاختبار والتقرير)</option>
                  </select>
                </div>
                <div class="form-group" style="margin-bottom:0;">
                  <label>اسم الملف (مثلاً notes.md أو module.py)</label>
                  <input id="newFileName" type="text" required placeholder="feature_update.md" />
                </div>
              </div>
              <div class="form-group">
                <label>محتوى الملف</label>
                <textarea id="newFileContent" rows="4" placeholder="# اكتب محتوى الملف أو الكود هنا..."></textarea>
              </div>
              <button type="submit" class="btn btn-primary btn-sm">💾 حفظ الملف في المشروع</button>
            </form>

            <div class="browser-grid">
              <div class="card" style="padding:14px; background:rgba(7,11,20,0.65);">
                <div style="font-size:0.84rem; color:var(--text-muted); margin-bottom:8px;">📁 هيكل المجلدات</div>
                <div id="fileTreeContainer" class="file-tree">جاري تحميل الملفات...</div>
              </div>
              <div>
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                  <strong id="activeFileName" style="color:var(--primary);">اختر ملفاً للمعاينة</strong>
                  <small id="activeFileSize" style="color:var(--text-muted);"></small>
                </div>
                <pre id="fileContentViewer" class="code-viewer">// اختر أي ملف من الشجرة لاستعراض محتواه هنا...</pre>
              </div>
            </div>
          </div>

          <!-- مختبر WebGL / GLSL Shader -->
          <div class="card">
            <div class="card-header">
              <h3>🎨 مختبر المؤثر البصري التفاعلي (WebGL / GLSL Shader Studio)</h3>
              <span class="badge badge-info">60 FPS • GPU Accelerated</span>
            </div>
            <p style="color:var(--text-muted); font-size:0.9rem; margin-bottom:12px;">
              حرّك مؤشر الفأرة فوق المعاينة للتفاعل الفوري. يتغير طيف الألوان تلقائياً بناءً على نسبة إنجاز المشروع الحالية!
            </p>
            <div class="shader-canvas-wrap">
              <canvas id="studioShaderCanvas"></canvas>
            </div>
            <div class="shader-controls">
              <div class="form-group" style="margin-bottom:0;">
                <label>نمط الـ Shader</label>
                <select id="shaderPresetSelect">
                  <option value="aurora">موجات الشبكة العصبية (Neural Aurora)</option>
                  <option value="plasma">بلازما الطاقة الكمّية (Quantum Plasma)</option>
                  <option value="cybergrid">تضاريس الشبكة الرقمية (Cyber Grid)</option>
                </select>
              </div>
              <div class="form-group" style="margin-bottom:0;">
                <label>سرعة الحركة (<span id="shaderSpeedVal">1.0</span>x)</label>
                <input id="shaderSpeedRange" type="range" min="0.2" max="2.5" step="0.1" value="1.0" />
              </div>
              <div class="form-group" style="margin-bottom:0;">
                <label>شدة الإضاءة (<span id="shaderIntensityVal">1.0</span>)</label>
                <input id="shaderIntensityRange" type="range" min="0.4" max="1.8" step="0.1" value="1.0" />
              </div>
            </div>
            <details>
              <summary style="cursor:pointer; color:var(--primary); font-weight:700; font-size:0.88rem;">عرض كود GLSL Fragment Shader الحي</summary>
              <pre id="shaderSourceViewer" class="code-viewer" style="margin-top:10px; max-height:240px;"></pre>
            </details>
          </div>
        </div>
      </section>
    </main>
  </div>

  <!-- ================= نافذة الشات بوت العائمة ================= -->
  <button id="chatFab" class="chat-fab hidden">🤖 الشات بوت الذكي</button>
  <div id="chatDrawer" class="chat-drawer hidden">
    <div class="chat-header">
      <div>
        <strong>🤖 شات بوت GradTrack</strong>
        <div style="font-size:0.74rem; color:var(--text-muted);">مرتبط مباشرة ببيانات مشروعك</div>
      </div>
      <button id="closeChatBtn" class="btn btn-ghost btn-sm">✕</button>
    </div>
    <div id="chatMessages" class="chat-messages"></div>
    <div id="chatSuggestions" class="chat-suggestions"></div>
    <form id="chatForm" class="chat-input-bar">
      <input id="chatInput" type="text" placeholder="اكتب سؤالك عن المشروع..." autocomplete="off" />
      <button type="submit" class="btn btn-primary btn-sm">إرسال</button>
    </form>
  </div>

  <script src="/js/shader.js"></script>
  <script src="/js/charts.js"></script>
  <script src="/js/api.js"></script>
  <script src="/js/app.js"></script>
</body>
</html>


==================== static/js/api.js ====================

/**
 * طبقة الاتصال بـ REST API وإدارة رمز الجلسة (Bearer Token)
 */
window.GradTrackAPI = {
  getToken() {
    return localStorage.getItem("gradtrack_token") || "";
  },
  setToken(token) {
    if (token) localStorage.setItem("gradtrack_token", token);
    else localStorage.removeItem("gradtrack_token");
  },

  async request(url, method = "GET", body = null) {
    const headers = { "Content-Type": "application/json" };
    const token = this.getToken();
    if (token) headers["Authorization"] = `Bearer ${token}`;

    const opts = { method, headers };
    if (body !== null) opts.body = JSON.stringify(body);

    const res = await fetch(url, opts);
    const data = await res.json().catch(() => ({}));
    if (!res.ok) {
      throw new Error(data.error || `HTTP Error ${res.status}`);
    }
    return data;
  },

  login(email, password) {
    return this.request("/api/auth/login", "POST", { email, password });
  },
  logout() {
    return this.request("/api/auth/logout", "POST", {});
  },
  me() {
    return this.request("/api/me");
  },
  getStudentDashboard(studentId = null) {
    const q = studentId ? `?student_id=${studentId}` : "";
    return this.request(`/api/student/dashboard${q}`);
  },
  getSupervisorStudents() {
    return this.request("/api/supervisor/students");
  },
  getAdminOverview() {
    return this.request("/api/admin/overview");
  },
  updateTaskStatus(task_id, status) {
    return this.request("/api/tasks/status", "POST", { task_id, status });
  },
  addSupervisorNote(project_id, note, rating) {
    return this.request("/api/supervisor/notes", "POST", { project_id, note, rating });
  },
  sendChatbotMessage(message, project_id = null) {
    return this.request("/api/chatbot", "POST", { message, project_id });
  },
  getBrowserTree() {
    return this.request("/api/browser/tree");
  },
  getBrowserFile(path) {
    return this.request(`/api/browser/file?path=${encodeURIComponent(path)}`);
  },
  createBrowserFile(folder, filename, content) {
    return this.request("/api/browser/create", "POST", { folder, filename, content });
  },
  adminCreateUser(payload) {
    return this.request("/api/admin/users", "POST", payload);
  },
  adminDeleteUser(user_id) {
    return this.request("/api/admin/users/delete", "POST", { user_id });
  },
  adminCreateProject(payload) {
    return this.request("/api/admin/projects", "POST", payload);
  },
  adminCreateTask(payload) {
    return this.request("/api/admin/tasks", "POST", payload);
  },
};


==================== static/js/app.js ====================

/**
 * GradTrack AI — Frontend Controller
 * يدير الحسابات الثلاثة (الطالب، المشرف، الأدمن)، العداد التنازلي،
 * وكيل الذكاء الاصطناعي، الشات بوت، متصفح المشروع، ومختبر الشادر.
 */
(function () {
  const state = {
    user: null,
    activeView: null,
    studentData: null,
    supervisorData: null,
    adminData: null,
    selectedSupervisorStudentId: null,
    countdownTimer: null,
    activeProjectId: null,
  };

  const ROLE_LABELS = {
    student: "طالب مشروع تخرج",
    supervisor: "مشرف المشروع / الدكتور",
    admin: "مدير النظام (Admin)",
  };

  const STATUS_LABELS = {
    completed: "منجزة ✅",
    in_progress: "قيد التنفيذ ⏳",
    pending: "قيد الانتظار ⏸️",
  };

  const PRIORITY_LABELS = {
    high: "عالية",
    medium: "متوسطة",
    low: "منخفضة",
  };

  function showToast(msg) {
    const el = document.getElementById("toast");
    el.textContent = msg;
    el.classList.remove("hidden");
    clearTimeout(el._t);
    el._t = setTimeout(() => el.classList.add("hidden"), 2800);
  }

  function escapeHtml(str) {
    return String(str ?? "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }

  // ---------------- Auth & Boot ----------------
  async function boot() {
    window.GradTrackShader.initBackground();
    bindLoginEvents();
    bindGlobalEvents();
    bindBrowserAndShaderEvents();
    bindChatbotEvents();

    if (window.GradTrackAPI.getToken()) {
      try {
        const res = await window.GradTrackAPI.me();
        onAuthenticated(res.user);
        return;
      } catch {
        window.GradTrackAPI.setToken("");
      }
    }
    showLogin();
  }

  function showLogin() {
    document.getElementById("loginView").classList.remove("hidden");
    document.getElementById("appShell").classList.add("hidden");
    document.getElementById("chatFab").classList.add("hidden");
    document.getElementById("chatDrawer").classList.add("hidden");
  }

  function bindLoginEvents() {
    document.querySelectorAll(".demo-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.getElementById("loginEmail").value = btn.dataset.email;
        document.getElementById("loginPassword").value = btn.dataset.pass;
        document.getElementById("loginForm").requestSubmit();
      });
    });

    document.getElementById("loginForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const errBox = document.getElementById("loginError");
      errBox.classList.add("hidden");
      const email = document.getElementById("loginEmail").value.trim();
      const password = document.getElementById("loginPassword").value;
      try {
        const res = await window.GradTrackAPI.login(email, password);
        window.GradTrackAPI.setToken(res.token);
        onAuthenticated(res.user);
      } catch (err) {
        errBox.textContent = err.message;
        errBox.classList.remove("hidden");
      }
    });
  }

  function bindGlobalEvents() {
    document.getElementById("logoutBtn").addEventListener("click", async () => {
      try { await window.GradTrackAPI.logout(); } catch {}
      window.GradTrackAPI.setToken("");
      state.user = null;
      clearInterval(state.countdownTimer);
      showLogin();
    });

    document.getElementById("refreshBtn").addEventListener("click", () => {
      loadActiveView(true);
      showToast("تم تحديث البيانات بنجاح");
    });

    document.getElementById("openChatTopBtn").addEventListener("click", () => {
      openChatDrawer();
    });
  }

  function onAuthenticated(user) {
    state.user = user;
    document.getElementById("loginView").classList.add("hidden");
    document.getElementById("appShell").classList.remove("hidden");
    document.getElementById("chatFab").classList.remove("hidden");

    document.getElementById("sidebarUserName").textContent = user.full_name;
    document.getElementById("sidebarUserDept").textContent = user.department || "";
    const roleBadge = document.getElementById("sidebarUserRole");
    roleBadge.textContent = ROLE_LABELS[user.role] || user.role;
    roleBadge.className = `role-badge role-${user.role}`;

    buildNavMenu(user.role);
    initChatWelcome();

    const defaultView =
      user.role === "student"
        ? "student"
        : user.role === "supervisor"
        ? "supervisor"
        : "admin";
    switchView(defaultView);
  }

  function buildNavMenu(role) {
    const nav = document.getElementById("navMenu");
    const items = [];
    if (role === "student") {
      items.push({ id: "student", icon: "📊", label: "لوحة بيانات الطالب" });
    }
    if (role === "supervisor") {
      items.push({ id: "supervisor", icon: "👨‍🏫", label: "لوحة متابعة الطلاب" });
    }
    if (role === "admin") {
      items.push({ id: "admin", icon: "🛡️", label: "لوحة تحكم الأدمن" });
      items.push({ id: "supervisor", icon: "👨‍🏫", label: "متابعة إنجاز الطلاب" });
    }
    items.push({ id: "ai", icon: "🤖", label: "وكيل الذكاء الاصطناعي" });
    items.push({ id: "browser", icon: "🗂️", label: "متصفح المشروع و Shader" });

    nav.innerHTML = items
      .map(
        (it) =>
          `<button class="nav-item" data-view="${it.id}"><span>${it.icon}</span><span>${it.label}</span></button>`
      )
      .join("");

    nav.querySelectorAll(".nav-item").forEach((btn) => {
      btn.addEventListener("click", () => switchView(btn.dataset.view));
    });
  }

  function switchView(viewId) {
    state.activeView = viewId;
    document.querySelectorAll(".nav-item").forEach((el) => {
      el.classList.toggle("active", el.dataset.view === viewId);
    });
    document.querySelectorAll(".view-section").forEach((el) => el.classList.add("hidden"));

    const titles = {
      student: ["لوحة بيانات الطالب", "متابعة الإنجاز الفعلي، المهام المنجزة، والوقت المتبقي للتسليم"],
      supervisor: ["لوحة مشرف المشروع / الدكتور", "مراقبة دقيقة لتقدم كل طالب وإضافة التقييمات والملاحظات"],
      admin: ["لوحة تحكم مدير النظام (Admin)", "إدارة الحسابات والمشاريع والمهام ومراقبة حالة النظام"],
      ai: ["وكيل الذكاء الاصطناعي (AI Agent)", "تحليل تلقائي لحالة المشروع، تنبيهات التأخر، واقتراح الخطوة التالية"],
      browser: ["متصفح المشروع ومختبر الـ Shader", "استعراض هيكل الملفات والمخرجات مع معاينة WebGL / GLSL تفاعلية"],
    };
    const [t, s] = titles[viewId] || ["لوحة التحكم", ""];
    document.getElementById("pageTitle").textContent = t;
    document.getElementById("pageSubtitle").textContent = s;

    const map = {
      student: "viewStudentDashboard",
      supervisor: "viewSupervisorDashboard",
      admin: "viewAdminDashboard",
      ai: "viewAIAgent",
      browser: "viewProjectBrowser",
    };
    document.getElementById(map[viewId]).classList.remove("hidden");
    loadActiveView();
  }

  async function loadActiveView() {
    if (state.activeView === "student") {
      await renderStudentDashboard();
    } else if (state.activeView === "supervisor") {
      await renderSupervisorDashboard();
    } else if (state.activeView === "admin") {
      await renderAdminDashboard();
    } else if (state.activeView === "ai") {
      await renderAIAgentView();
    } else if (state.activeView === "browser") {
      await loadProjectBrowserTree();
      window.GradTrackShader.initStudio();
      updateShaderSourceCode("aurora");
    }
  }

  // ---------------- 1. Student Dashboard ----------------
  async function renderStudentDashboard(studentId = null) {
    const container = document.getElementById("viewStudentDashboard");
    container.innerHTML = `<div class="card">جاري تحميل بيانات المشروع...</div>`;
    try {
      const data = await window.GradTrackAPI.getStudentDashboard(studentId);
      state.studentData = data;
      if (!data.project) {
        container.innerHTML = `<div class="card"><h3>لا يوجد مشروع مسند لهذا الحساب بعد</h3><p style="color:var(--text-muted)">تواصل مع الأدمن لإسناد مشروع تخرج لحسابك.</p></div>`;
        return;
      }

      const { project, tasks, notes, metrics, ai_agent } = data;
      state.activeProjectId = project.id;
      window.GradTrackShader.setGlobalProgress(metrics.progress_pct);

      const bannerClass = metrics.has_achieved ? "yes" : "no";
      const bannerTitle = metrics.has_achieved
        ? "✅ نعم — الطالب أنجز جزءاً فعلياً من المشروع"
        : "🚨 لا — لم يتم إنجاز أي مهمة من المشروع حتى الآن";

      container.innerHTML = `
        <div class="achievement-banner ${bannerClass}">
          <div>
            <div style="font-size:0.84rem; color:var(--text-muted); margin-bottom:4px;">المشروع: ${escapeHtml(project.title)}</div>
            <h2 style="font-size:1.25rem; margin-bottom:4px;">${bannerTitle}</h2>
            <p style="font-size:0.9rem; color:#e2e8f0;">${escapeHtml(metrics.achievement_label)} • المشرف: ${escapeHtml(project.supervisor_name || "غير محدد")}</p>
          </div>
          <div>
            <div style="font-size:0.78rem; color:var(--text-muted); margin-bottom:6px; text-align:center;">⏳ الوقت المتبقي للتسليم</div>
            <div class="countdown-box" id="studentCountdown">
              <div class="cd-unit"><span class="num" id="cdDays">00</span><span class="lbl">يوم</span></div>
              <div class="cd-unit"><span class="num" id="cdHours">00</span><span class="lbl">ساعة</span></div>
              <div class="cd-unit"><span class="num" id="cdMins">00</span><span class="lbl">دقيقة</span></div>
              <div class="cd-unit"><span class="num" id="cdSecs">00</span><span class="lbl">ثانية</span></div>
            </div>
          </div>
        </div>

        <div class="grid-4">
          <div class="kpi-card">
            <div class="label">المهام المنجزة من الإجمالي</div>
            <div class="value" style="color:var(--accent);">${metrics.completed_tasks} / ${metrics.total_tasks}</div>
            <div class="sub">قيد التنفيذ: ${metrics.in_progress_tasks} • متبقية: ${metrics.pending_tasks}</div>
          </div>
          <div class="kpi-card">
            <div class="label">نسبة التقدم الكلية</div>
            <div class="value" style="color:var(--primary);">${metrics.progress_pct}%</div>
            <div class="progress-track"><div class="progress-fill" style="width:${metrics.progress_pct}%"></div></div>
          </div>
          <div class="kpi-card">
            <div class="label">حالة الوكيل الذكي (AI Agent)</div>
            <div class="value" style="font-size:1.15rem; margin-top:6px;">
              <span class="badge badge-${ai_agent.health_code}">${escapeHtml(ai_agent.health_status)}</span>
            </div>
            <div class="sub">مؤشر الخطورة: ${ai_agent.risk_score}/100</div>
          </div>
          <div class="kpi-card">
            <div class="label">تقييم الدكتور المشرف</div>
            <div class="value" style="color:var(--purple);">${project.grade !== null ? project.grade + " / 100" : "قيد التقييم"}</div>
            <div class="sub">الموعد النهائي: ${escapeHtml(project.deadline)}</div>
          </div>
        </div>

        <div class="grid-2">
          <div class="kpi-card">
            <div class="label">عدد مرات دخولك إلى الموقع</div>
            <div class="value" style="color:var(--primary);">${Number(data.student?.login_count || 0)}</div>
            <div class="sub">إجمالي مرات تسجيل الدخول بهذا الحساب</div>
          </div>
          <div class="card">
            <div class="card-header"><h3>👨‍🏫 بيانات المدرس والشعبة</h3></div>
            <p><strong>اسم المدرس:</strong> ${escapeHtml(project.supervisor_name || "غير محدد")}</p>
            <p style="margin-top:8px;"><strong>التخصص:</strong> ${escapeHtml(project.supervisor_department || "غير محدد")}</p>
            <p style="margin-top:8px;"><strong>رقم الشعبة:</strong> ${escapeHtml(project.section_number || "غير محدد")}</p>
          </div>
        </div>

        <div class="grid-2">
          <div class="card" style="display:flex; flex-direction:column; align-items:center; justify-content:center;">
            <div class="card-header" style="width:100%;">
              <h3>📈 مؤشر الإنجاز الدائري</h3>
              <span class="badge badge-${metrics.has_achieved ? "success" : "danger"}">${metrics.has_achieved ? "أنجز" : "لم ينجز بعد"}</span>
            </div>
            <canvas id="studentRingChart"></canvas>
            <p style="font-size:0.84rem; color:var(--text-muted); margin-top:8px;">الوتيرة المطلوبة: ${escapeHtml(ai_agent.required_pace)}</p>
          </div>

          <div class="card">
            <div class="card-header">
              <h3>📊 التقدم حسب مراحل المشروع</h3>
              <span class="badge badge-info">${metrics.stage_breakdown.length} مراحل</span>
            </div>
            <canvas id="studentStageChart"></canvas>
          </div>
        </div>

        <div class="grid-2">
          <div class="card">
            <div class="card-header">
              <h3>🤖 توصية وكيل الذكاء الاصطناعي الفورية</h3>
              <span class="badge badge-${ai_agent.health_code}">تحليل تلقائي</span>
            </div>
            ${ai_agent.alerts
              .map(
                (a) =>
                  `<div class="alert-item ${a.level}"><strong>${escapeHtml(a.title)}</strong><div style="font-size:0.86rem; color:#cbd5e1;">${escapeHtml(a.message)}</div></div>`
              )
              .join("")}
            <div style="margin-top:12px; padding:12px; background:rgba(56,189,248,0.08); border:1px solid rgba(56,189,248,0.25); border-radius:10px;">
              <strong style="color:var(--primary);">🎯 الخطوة التالية المقترحة:</strong>
              <div style="font-weight:700; margin:4px 0;">${escapeHtml(ai_agent.next_step.task_title)}</div>
              <small style="color:var(--text-muted);">الإطار الزمني المقترح: ${escapeHtml(ai_agent.next_step.recommended_window)}</small>
            </div>
          </div>

          <div class="card">
            <div class="card-header">
              <h3>👨‍🏫 ملاحظات الدكتور المشرف</h3>
              <span class="badge badge-info">${notes.length} ملاحظات</span>
            </div>
            ${
              notes.length
                ? notes
                    .map(
                      (n) => `
                  <div class="alert-item" style="border-right-color:var(--purple);">
                    <div style="display:flex; justify-content:space-between; font-size:0.8rem; color:var(--text-muted); margin-bottom:4px;">
                      <strong>${escapeHtml(n.supervisor_name)}</strong>
                      <span>${escapeHtml(n.created_at)}</span>
                    </div>
                    <div style="font-size:0.9rem;">${escapeHtml(n.note)}</div>
                    ${n.rating !== null ? `<div style="margin-top:6px;"><span class="badge badge-success">التقييم: ${n.rating}/100</span></div>` : ""}
                  </div>`
                    )
                    .join("")
                : `<p style="color:var(--text-muted);">لا توجد ملاحظات مسجلة من المشرف بعد.</p>`
            }
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <h3>✅ قائمة مهام المشروع (يمكنك تحديث الحالة مباشرة)</h3>
            <span class="badge badge-info">تحديث لحظي</span>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>المهمة</th>
                  <th>المرحلة</th>
                  <th>الأولوية</th>
                  <th>المخرج</th>
                  <th>الحالة</th>
                  <th>ملاحظة</th>
                </tr>
              </thead>
              <tbody>
                ${tasks
                  .map(
                    (t) => `
                  <tr>
                    <td><strong>${escapeHtml(t.title)}</strong></td>
                    <td>${escapeHtml(t.stage)}</td>
                    <td>${PRIORITY_LABELS[t.priority] || t.priority}</td>
                    <td><code style="color:#7dd3fc;">${escapeHtml(t.deliverable || "—")}</code></td>
                    <td><span class="badge badge-${t.status}">${STATUS_LABELS[t.status]}</span></td>
                    <td><small style="color:var(--text-muted);">تُحدَّث الحالة من قِبل المشرف</small></td>
                  </tr>`
                  )
                  .join("")}
              </tbody>
            </table>
          </div>
        </div>
      `;

      // Render Canvas Charts
      window.GradTrackCharts.drawProgressRing("studentRingChart", metrics.progress_pct, metrics.completed_tasks, metrics.total_tasks);
      window.GradTrackCharts.drawStageBars("studentStageChart", metrics.stage_breakdown);

      // Start live countdown
      startCountdown(metrics.remaining_seconds);

    } catch (err) {
      container.innerHTML = `<div class="error-msg">${escapeHtml(err.message)}</div>`;
    }
  }

  function startCountdown(initialSeconds) {
    clearInterval(state.countdownTimer);
    let secs = Math.max(0, initialSeconds);
    const tick = () => {
      const d = Math.floor(secs / 86400);
      const h = Math.floor((secs % 86400) / 3600);
      const m = Math.floor((secs % 3600) / 60);
      const s = secs % 60;
      const set = (id, v) => {
        const el = document.getElementById(id);
        if (el) el.textContent = String(v).padStart(2, "0");
      };
      set("cdDays", d);
      set("cdHours", h);
      set("cdMins", m);
      set("cdSecs", s);
      if (secs > 0) secs--;
    };
    tick();
    state.countdownTimer = setInterval(tick, 1000);
  }

  // ---------------- 2. Supervisor Dashboard ----------------
  async function renderSupervisorDashboard() {
    const container = document.getElementById("viewSupervisorDashboard");
    container.innerHTML = `<div class="card">جاري تحميل قائمة الطلاب...</div>`;
    try {
      const data = await window.GradTrackAPI.getSupervisorStudents();
      state.supervisorData = data;
      const { students, cohort_summary } = data;
      window.GradTrackShader.setGlobalProgress(cohort_summary.avg_progress);

      if (students.length && !state.selectedSupervisorStudentId) {
        state.selectedSupervisorStudentId = students[0].project.student_id;
      }
      const selected = students.find((s) => s.project.student_id === state.selectedSupervisorStudentId) || students[0];
      if (selected) state.activeProjectId = selected.project.id;

      container.innerHTML = `
        <div class="grid-4">
          <div class="kpi-card">
            <div class="label">إجمالي الطلاب تحت الإشراف</div>
            <div class="value">${cohort_summary.total_students}</div>
            <div class="sub">متوسط التقدم: ${cohort_summary.avg_progress}%</div>
          </div>
          <div class="kpi-card">
            <div class="label">طلاب أنجزوا مهام</div>
            <div class="value" style="color:var(--accent);">${cohort_summary.achieved_students}</div>
            <div class="sub">بدأوا العمل الفعلي</div>
          </div>
          <div class="kpi-card">
            <div class="label">لم ينجزوا شيئاً بعد</div>
            <div class="value" style="color:var(--danger);">${cohort_summary.not_started_students}</div>
            <div class="sub">يحتاجون متابعة عاجلة</div>
          </div>
          <div class="kpi-card">
            <div class="label">حالات خطرة (رصد AI Agent)</div>
            <div class="value" style="color:var(--warning);">${cohort_summary.at_risk_students}</div>
            <div class="sub">مؤشر خطورة ≥ 65%</div>
          </div>
        </div>

        <div class="card" style="margin-bottom:18px;">
          <div class="card-header">
            <h3>📋 قائمة الطلاب وحالة إنجازهم الدقيقة</h3>
            <span class="badge badge-info">انقر على "متابعة" لعرض التفاصيل وإضافة تقييم</span>
          </div>
          <div class="form-group" style="max-width:420px; margin:12px 0;">
            <label for="supervisorStudentSearch">🔎 البحث باسم الطالب</label>
            <input id="supervisorStudentSearch" type="search" placeholder="اكتب اسم الطالب للبحث..." />
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>الطالب</th>
                  <th>مرات الدخول</th>
                  <th>المشروع</th>
                  <th>هل أنجز؟</th>
                  <th>المهام المنجزة / المتبقية</th>
                  <th>نسبة التقدم</th>
                  <th>الوقت المتبقي</th>
                  <th>تقييم AI Agent</th>
                  <th>إجراء</th>
                </tr>
              </thead>
              <tbody>
                ${students
                  .map(
                    (s) => `
                  <tr>
                    <td><strong>${escapeHtml(s.project.student_name)}</strong><br><small style="color:var(--text-muted)">${escapeHtml(s.project.student_department)}</small></td>
                    <td>${Number(s.student_login_count || 0)}</td>
                    <td>${escapeHtml(s.project.title)}</td>
                    <td><span class="badge badge-${s.metrics.has_achieved ? "success" : "danger"}">${s.metrics.has_achieved ? "نعم ✅" : "لا ❌"}</span></td>
                    <td>منجز: <strong>${s.metrics.completed_tasks}</strong> • متبقي: <strong>${s.metrics.remaining_tasks}</strong></td>
                    <td style="min-width:120px;">
                      <strong>${s.metrics.progress_pct}%</strong>
                      <div class="progress-track"><div class="progress-fill" style="width:${s.metrics.progress_pct}%"></div></div>
                    </td>
                    <td>${s.metrics.remaining_days} يوم</td>
                    <td><span class="badge badge-${s.ai_agent.health_code}">${escapeHtml(s.ai_agent.health_status)}</span></td>
                    <td><button class="btn btn-primary btn-sm inspect-student-btn" data-student-id="${s.project.student_id}">متابعة وتقييم</button></td>
                  </tr>`
                  )
                  .join("")}
              </tbody>
            </table>
          </div>
        </div>

        ${selected ? renderSupervisorDetailPanel(selected) : ""}
      `;

      const searchBox = document.getElementById("supervisorStudentSearch");
      if (searchBox) searchBox.addEventListener("input", () => {
        const q = searchBox.value.trim().toLowerCase();
        container.querySelectorAll("tbody tr").forEach((row) => {
          row.style.display = row.textContent.toLowerCase().includes(q) ? "" : "none";
        });
      });

      container.querySelectorAll(".inspect-student-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          state.selectedSupervisorStudentId = Number(btn.dataset.studentId);
          renderSupervisorDashboard();
        });
      });

      container.querySelectorAll(".supervisor-task-status").forEach((sel) => {
        sel.addEventListener("change", async () => {
          try {
            await window.GradTrackAPI.updateTaskStatus(Number(sel.dataset.taskId), sel.value);
            showToast("تم تحديث حالة المهمة بواسطة المشرف");
            await renderSupervisorDashboard();
          } catch (err) { showToast("خطأ: " + err.message); }
        });
      });

      const addTaskForm = document.getElementById("supervisorAddTaskForm");
      if (addTaskForm) addTaskForm.addEventListener("submit", async (e) => {
        e.preventDefault();
        try {
          await window.GradTrackAPI.adminCreateTask({
            project_id: Number(addTaskForm.dataset.projectId),
            title: document.getElementById("supervisorNewTaskTitle").value.trim(),
            stage: document.getElementById("supervisorNewTaskStage").value,
            priority: document.getElementById("supervisorNewTaskPriority").value
          });
          showToast("تمت إضافة المهمة إلى مشروع الطالب");
          await renderSupervisorDashboard();
        } catch (err) { showToast("خطأ: " + err.message); }
      });

      const noteForm = document.getElementById("supervisorNoteForm");
      if (noteForm) {
        noteForm.addEventListener("submit", async (e) => {
          e.preventDefault();
          const pid = Number(noteForm.dataset.projectId);
          const note = document.getElementById("supNoteText").value.trim();
          const rating = document.getElementById("supNoteRating").value;
          try {
            await window.GradTrackAPI.addSupervisorNote(pid, note, rating);
            showToast("تم حفظ الملاحظة والتقييم وإرسالها للطالب");
            renderSupervisorDashboard();
          } catch (err) {
            showToast("خطأ: " + err.message);
          }
        });
      }
    } catch (err) {
      container.innerHTML = `<div class="error-msg">${escapeHtml(err.message)}</div>`;
    }
  }

  function renderSupervisorDetailPanel(item) {
    const { project, tasks, notes, metrics, ai_agent } = item;
    return `
      <div class="grid-2">
        <div class="card">
          <div class="card-header">
            <h3>🤖 ملخص الوكيل الذكي للطالب: ${escapeHtml(project.student_name)}</h3>
            <span class="badge badge-${ai_agent.health_code}">خطورة: ${ai_agent.risk_score}/100</span>
          </div>
          <p style="background:rgba(15,23,42,0.7); padding:14px; border-radius:10px; border:1px solid var(--border); font-size:0.92rem; margin-bottom:14px;">
            ${escapeHtml(ai_agent.supervisor_summary)}
          </p>
          <h4 style="margin-bottom:8px; font-size:0.94rem;">تفاصيل المهام (${metrics.completed_tasks}/${metrics.total_tasks}):</h4>
          <div style="display:flex; flex-direction:column; gap:6px; max-height:240px; overflow-y:auto;">
            ${tasks
              .map(
                (t) => `
              <div style="display:flex; justify-content:space-between; align-items:center; padding:8px 10px; background:rgba(30,41,59,0.5); border-radius:8px; font-size:0.86rem;">
                <span>${escapeHtml(t.title)} <small style="color:var(--text-muted)">(${escapeHtml(t.stage)})</small></span>
                <select class="supervisor-task-status" data-task-id="${t.id}" style="width:auto; padding:5px;">
                  <option value="pending" ${t.status === "pending" ? "selected" : ""}>قيد الانتظار</option>
                  <option value="in_progress" ${t.status === "in_progress" ? "selected" : ""}>قيد التنفيذ</option>
                  <option value="completed" ${t.status === "completed" ? "selected" : ""}>منجزة</option>
                </select>
              </div>`
              )
              .join("")}
          </div>
          <form id="supervisorAddTaskForm" data-project-id="${project.id}" style="margin-top:14px; padding:12px; border:1px solid var(--border); border-radius:10px;">
            <strong>➕ إضافة مهمة للمشروع</strong>
            <div class="form-group" style="margin-top:8px;"><input id="supervisorNewTaskTitle" required placeholder="اسم المهمة الجديدة" /></div>
            <div class="grid-2" style="gap:8px;">
              <select id="supervisorNewTaskStage">
                <option value="التحليل والتخطيط">التحليل والتخطيط</option><option value="التصميم">التصميم</option><option value="التنفيذ" selected>التنفيذ</option><option value="الاختبار">الاختبار</option><option value="التسليم النهائي">التسليم النهائي</option>
              </select>
              <select id="supervisorNewTaskPriority"><option value="high">أولوية عالية</option><option value="medium" selected>أولوية متوسطة</option><option value="low">أولوية منخفضة</option></select>
            </div>
            <button class="btn btn-primary btn-sm" type="submit" style="margin-top:8px;">إضافة المهمة</button>
          </form>
        </div>

        <div class="card">
          <div class="card-header">
            <h3>📝 إضافة ملاحظة وتقييم للطالب</h3>
            <span class="badge badge-info">التقييم الحالي: ${project.grade !== null ? project.grade + "/100" : "غير مرصود"}</span>
          </div>
          <form id="supervisorNoteForm" data-project-id="${project.id}">
            <div class="form-group">
              <label>ملاحظات وتوجيهات المشرف</label>
              <textarea id="supNoteText" rows="3" required placeholder="اكتب توجيهك أو تقييمك للطالب هنا..."></textarea>
            </div>
            <div class="form-group">
              <label>التقييم الرقمي من 100 (اختياري)</label>
              <input id="supNoteRating" type="number" min="0" max="100" value="${project.grade ?? ""}" placeholder="مثلاً: 90" />
            </div>
            <button type="submit" class="btn btn-accent">💾 حفظ الملاحظة والتقييم</button>
          </form>

          <div style="margin-top:16px;">
            <strong style="font-size:0.88rem; color:var(--text-muted);">الملاحظات السابقة (${notes.length}):</strong>
            <div style="margin-top:8px; max-height:150px; overflow-y:auto;">
              ${notes
                .map(
                  (n) => `<div class="alert-item" style="font-size:0.84rem; padding:8px 10px;"><div>${escapeHtml(n.note)}</div><small style="color:var(--text-muted)">${escapeHtml(n.created_at)}</small></div>`
                )
                .join("") || "<p style='color:var(--text-muted); font-size:0.84rem;'>لا توجد ملاحظات سابقة.</p>"}
            </div>
          </div>
        </div>
      </div>
    `;
  }

  // ---------------- 3. Admin Dashboard ----------------
  async function renderAdminDashboard() {
    const container = document.getElementById("viewAdminDashboard");
    container.innerHTML = `<div class="card">جاري تحميل بيانات النظام...</div>`;
    try {
      const data = await window.GradTrackAPI.getAdminOverview();
      state.adminData = data;
      const { stats, users, projects, logs } = data;
      const pct = stats.total_tasks ? Math.round((stats.completed_tasks / stats.total_tasks) * 100) : 0;
      window.GradTrackShader.setGlobalProgress(pct);

      const studentsList = users.filter((u) => u.role === "student");
      const supervisorsList = users.filter((u) => u.role === "supervisor");

      container.innerHTML = `
        <div class="grid-4">
          <div class="kpi-card">
            <div class="label">إجمالي الحسابات</div>
            <div class="value">${stats.total_users}</div>
            <div class="sub">طلاب: ${stats.students_count} • مشرفون: ${stats.supervisors_count} • أدمن: ${stats.admins_count}</div>
          </div>
          <div class="kpi-card">
            <div class="label">المشاريع المسجلة</div>
            <div class="value" style="color:var(--primary);">${stats.total_projects}</div>
            <div class="sub">نشطة في قاعدة البيانات</div>
          </div>
          <div class="kpi-card">
            <div class="label">المهام المنجزة بالنظام</div>
            <div class="value" style="color:var(--accent);">${stats.completed_tasks} / ${stats.total_tasks}</div>
            <div class="sub">نسبة الإنجاز العامة: ${pct}%</div>
          </div>
          <div class="kpi-card">
            <div class="label">حالة النظام</div>
            <div class="value" style="font-size:1rem; color:var(--accent); margin-top:8px;">● متصل ومستقر</div>
            <div class="sub">${escapeHtml(stats.system_status)}</div>
          </div>
        </div>

        <div class="grid-2">
          <div class="card">
            <div class="card-header"><h3>👥 إدارة الحسابات</h3></div>
            <form id="adminAddUserForm" style="margin-bottom:16px; padding:12px; background:rgba(15,23,42,0.7); border-radius:10px; border:1px solid var(--border);">
              <div style="font-weight:700; margin-bottom:8px; font-size:0.9rem;">➕ إضافة حساب جديد</div>
              <div class="grid-2" style="gap:8px; margin-bottom:8px;">
                <input id="newUName" required placeholder="الاسم الكامل" />
                <input id="newUEmail" type="email" required placeholder="البريد الإلكتروني" />
                <input id="newUPass" type="password" required placeholder="كلمة المرور" value="123456" />
                <select id="newURole">
                  <option value="student">طالب (Student)</option>
                  <option value="supervisor">مشرف / دكتور (Supervisor)</option>
                  <option value="admin">أدمن (Admin)</option>
                </select>
              </div>
              <button type="submit" class="btn btn-primary btn-sm">إنشاء الحساب</button>
            </form>

            <div class="table-wrap">
              <table>
                <thead><tr><th>الاسم</th><th>البريد</th><th>الصلاحية</th><th>حذف</th></tr></thead>
                <tbody>
                  ${users
                    .map(
                      (u) => `
                    <tr>
                      <td><strong>${escapeHtml(u.full_name)}</strong></td>
                      <td style="font-size:0.82rem;">${escapeHtml(u.email)}</td>
                      <td><span class="role-badge role-${u.role}">${u.role}</span></td>
                      <td>
                        ${
                          u.id !== state.user.id
                            ? `<button class="btn btn-danger btn-sm del-user-btn" data-uid="${u.id}">حذف</button>`
                            : `<small style="color:var(--text-muted)">حسابك</small>`
                        }
                      </td>
                    </tr>`
                    )
                    .join("")}
                </tbody>
              </table>
            </div>
          </div>

          <div class="card">
            <div class="card-header"><h3>📁 إدارة المشاريع والمهام</h3></div>
            <form id="adminAddProjectForm" style="margin-bottom:14px; padding:12px; background:rgba(15,23,42,0.7); border-radius:10px; border:1px solid var(--border);">
              <div style="font-weight:700; margin-bottom:8px; font-size:0.9rem;">➕ إنشاء مشروع جديد</div>
              <div class="form-group" style="margin-bottom:8px;"><input id="newPTitle" required placeholder="عنوان المشروع" /></div>
              <div class="grid-2" style="gap:8px; margin-bottom:8px;">
                <select id="newPStudent" required>
                  ${studentsList.map((s) => `<option value="${s.id}">الطالب: ${escapeHtml(s.full_name)}</option>`).join("")}
                </select>
                <select id="newPSupervisor">
                  ${supervisorsList.map((s) => `<option value="${s.id}">المشرف: ${escapeHtml(s.full_name)}</option>`).join("")}
                </select>
              </div>
              <div class="grid-2" style="gap:8px; margin-bottom:8px;">
                <div class="form-group" style="margin:0;"><label style="font-size:0.78rem;">موعد التسليم النهائي</label><input id="newPDeadline" type="date" required /></div>
                <div class="form-group" style="margin:0;"><label style="font-size:0.78rem;">رقم الشعبة</label><input id="newPSection" placeholder="مثال: 1 أو A" /></div>
              </div>
              <button type="submit" class="btn btn-accent btn-sm">إنشاء المشروع</button>
            </form>

            <form id="adminAddTaskForm" style="padding:12px; background:rgba(15,23,42,0.7); border-radius:10px; border:1px solid var(--border);">
              <div style="font-weight:700; margin-bottom:8px; font-size:0.9rem;">➕ إضافة مهمة لمشروع قائم</div>
              <div class="grid-2" style="gap:8px; margin-bottom:8px;">
                <select id="newTProject" required>
                  ${projects.map((p) => `<option value="${p.id}">${escapeHtml(p.student_name)} — ${escapeHtml(p.title.slice(0, 26))}</option>`).join("")}
                </select>
                <input id="newTTitle" required placeholder="عنوان المهمة الجديدة" />
                <select id="newTStage">
                  <option value="التحليل والتخطيط">التحليل والتخطيط</option>
                  <option value="التصميم">التصميم</option>
                  <option value="التنفيذ" selected>التنفيذ</option>
                  <option value="الاختبار">الاختبار</option>
                  <option value="التسليم النهائي">التسليم النهائي</option>
                </select>
                <select id="newTPriority">
                  <option value="high">أولوية عالية</option>
                  <option value="medium" selected>أولوية متوسطة</option>
                  <option value="low">أولوية منخفضة</option>
                </select>
              </div>
              <button type="submit" class="btn btn-primary btn-sm">إضافة المهمة</button>
            </form>
          </div>
        </div>

        <div class="card">
          <div class="card-header"><h3>📜 سجل مراقبة نشاط النظام (Live Activity Logs)</h3></div>
          <div class="table-wrap">
            <table>
              <thead><tr><th>الوقت</th><th>المستخدم</th><th>الدور</th><th>العملية</th></tr></thead>
              <tbody>
                ${logs
                  .map(
                    (l) => `
                  <tr>
                    <td style="font-size:0.8rem; color:var(--text-muted); direction:ltr; text-align:right;">${escapeHtml(l.created_at)}</td>
                    <td><strong>${escapeHtml(l.user_name)}</strong></td>
                    <td><span class="role-badge role-${l.role}">${l.role}</span></td>
                    <td>${escapeHtml(l.action)}</td>
                  </tr>`
                  )
                  .join("")}
              </tbody>
            </table>
          </div>
        </div>
      `;

      // Bind Admin forms
      document.getElementById("adminAddUserForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        try {
          await window.GradTrackAPI.adminCreateUser({
            full_name: document.getElementById("newUName").value,
            email: document.getElementById("newUEmail").value,
            password: document.getElementById("newUPass").value,
            role: document.getElementById("newURole").value,
          });
          showToast("تم إنشاء الحساب الجديد بنجاح");
          renderAdminDashboard();
        } catch (err) {
          showToast("خطأ: " + err.message);
        }
      });

      container.querySelectorAll(".del-user-btn").forEach((btn) => {
        btn.addEventListener("click", async () => {
          if (!confirm("هل أنت متأكد من حذف هذا الحساب؟")) return;
          try {
            await window.GradTrackAPI.adminDeleteUser(Number(btn.dataset.uid));
            showToast("تم حذف الحساب");
            renderAdminDashboard();
          } catch (err) {
            showToast("خطأ: " + err.message);
          }
        });
      });

      document.getElementById("adminAddProjectForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        try {
          await window.GradTrackAPI.adminCreateProject({
            title: document.getElementById("newPTitle").value,
            student_id: Number(document.getElementById("newPStudent").value),
            supervisor_id: Number(document.getElementById("newPSupervisor").value),
            deadline: document.getElementById("newPDeadline").value,
            section_number: document.getElementById("newPSection").value,
          });
          showToast("تم إنشاء المشروع بنجاح");
          renderAdminDashboard();
        } catch (err) {
          showToast("خطأ: " + err.message);
        }
      });

      document.getElementById("adminAddTaskForm").addEventListener("submit", async (e) => {
        e.preventDefault();
        try {
          await window.GradTrackAPI.adminCreateTask({
            project_id: Number(document.getElementById("newTProject").value),
            title: document.getElementById("newTTitle").value,
            stage: document.getElementById("newTStage").value,
            priority: document.getElementById("newTPriority").value,
          });
          showToast("تمت إضافة المهمة بنجاح");
          renderAdminDashboard();
        } catch (err) {
          showToast("خطأ: " + err.message);
        }
      });
    } catch (err) {
      container.innerHTML = `<div class="error-msg">${escapeHtml(err.message)}</div>`;
    }
  }

  // ---------------- 4. AI Agent Dedicated View ----------------
  async function renderAIAgentView() {
    const container = document.getElementById("viewAIAgent");
    container.innerHTML = `<div class="card">جاري تشغيل وكيل الذكاء الاصطناعي وتحليل البيانات...</div>`;
    try {
      if (state.user.role === "student") {
        const data = await window.GradTrackAPI.getStudentDashboard();
        const { project, metrics, ai_agent } = data;
        if (!project) {
          container.innerHTML = `<div class="card">لا يوجد مشروع لتحليله حالياً.</div>`;
          return;
        }
        container.innerHTML = `
          <div class="grid-2">
            <div class="card">
              <div class="card-header">
                <h3>🧠 التحليل التلقائي لحالة المشروع</h3>
                <span class="badge badge-${ai_agent.health_code}">${escapeHtml(ai_agent.health_status)}</span>
              </div>
              <p style="margin-bottom:14px; color:#cbd5e1;">${escapeHtml(ai_agent.supervisor_summary)}</p>
              <div style="display:flex; gap:12px; flex-wrap:wrap; margin-bottom:14px;">
                <span class="badge badge-info">مؤشر الخطورة: ${ai_agent.risk_score}/100</span>
                <span class="badge badge-success">الوتيرة المطلوبة: ${escapeHtml(ai_agent.required_pace)}</span>
                <span class="badge badge-warning">المتبقي: ${metrics.remaining_days} يوم</span>
              </div>
              <h4 style="margin-bottom:8px;">🔔 التنبيهات الذكية</h4>
              ${ai_agent.alerts
                .map(
                  (a) =>
                    `<div class="alert-item ${a.level}"><strong>${escapeHtml(a.title)}</strong><div style="font-size:0.88rem;">${escapeHtml(a.message)}</div></div>`
                )
                .join("")}
            </div>

            <div class="card">
              <div class="card-header">
                <h3>🎯 خطة الخطوة التالية (Next Best Action)</h3>
                <span class="badge badge-info">${escapeHtml(ai_agent.next_step.recommended_window)}</span>
              </div>
              <h4 style="color:var(--primary); margin-bottom:10px;">${escapeHtml(ai_agent.next_step.task_title)}</h4>
              <ol style="padding-right:20px; display:flex; flex-direction:column; gap:10px; font-size:0.92rem;">
                ${ai_agent.next_step.action_plan.map((step) => `<li>${escapeHtml(step)}</li>`).join("")}
              </ol>
            </div>
          </div>
        `;
      } else {
        const data = await window.GradTrackAPI.getSupervisorStudents();
        container.innerHTML = `
          <div class="card" style="margin-bottom:16px;">
            <div class="card-header">
              <h3>🧠 التقرير التنفيذي التلقائي من الوكيل الذكي لجميع الطلاب</h3>
              <span class="badge badge-info">تحديث لحظي من قاعدة البيانات</span>
            </div>
            <div style="display:flex; flex-direction:column; gap:12px;">
              ${data.students
                .map(
                  (s) => `
                <div class="alert-item ${s.ai_agent.health_code === "critical" ? "critical" : s.ai_agent.health_code === "warning" ? "warning" : "success"}">
                  <div style="display:flex; justify-content:space-between; flex-wrap:wrap; gap:8px; margin-bottom:6px;">
                    <strong>${escapeHtml(s.project.student_name)} — ${escapeHtml(s.project.title)}</strong>
                    <span class="badge badge-${s.ai_agent.health_code}">${escapeHtml(s.ai_agent.health_status)} (خطورة ${s.ai_agent.risk_score}/100)</span>
                  </div>
                  <div style="font-size:0.9rem; color:#e2e8f0;">${escapeHtml(s.ai_agent.supervisor_summary)}</div>
                </div>`
                )
                .join("")}
            </div>
          </div>
        `;
      }
    } catch (err) {
      container.innerHTML = `<div class="error-msg">${escapeHtml(err.message)}</div>`;
    }
  }

  // ---------------- 5. Project Browser & Shader Studio ----------------
  async function loadProjectBrowserTree() {
    const treeEl = document.getElementById("fileTreeContainer");
    try {
      const data = await window.GradTrackAPI.getBrowserTree();
      let firstFile = null;
      const renderNodes = (nodes) =>
        nodes
          .map((n) => {
            if (n.type === "folder") {
              return `<div class="tree-folder">📂 ${escapeHtml(n.name)}</div>${renderNodes(n.children || [])}`;
            }
            if (!firstFile) firstFile = n.path;
            return `<div class="tree-file" data-path="${escapeHtml(n.path)}"><span>📄 ${escapeHtml(n.name)}</span><small style="color:var(--text-muted)">${n.size}B</small></div>`;
          })
          .join("");

      treeEl.innerHTML = renderNodes(data.tree);
      treeEl.querySelectorAll(".tree-file").forEach((el) => {
        el.addEventListener("click", () => {
          treeEl.querySelectorAll(".tree-file").forEach((f) => f.classList.remove("active"));
          el.classList.add("active");
          openBrowserFile(el.dataset.path);
        });
      });

      if (firstFile) {
        const firstEl = treeEl.querySelector(`.tree-file[data-path="${CSS.escape(firstFile)}"]`);
        if (firstEl) firstEl.classList.add("active");
        openBrowserFile(firstFile);
      }
    } catch (err) {
      treeEl.innerHTML = `<div class="error-msg">${escapeHtml(err.message)}</div>`;
    }
  }

  async function openBrowserFile(path) {
    try {
      const file = await window.GradTrackAPI.getBrowserFile(path);
      document.getElementById("activeFileName").textContent = file.path;
      document.getElementById("activeFileSize").textContent = `${file.size} بايت`;
      document.getElementById("fileContentViewer").textContent = file.content;
    } catch (err) {
      showToast("تعذر فتح الملف: " + err.message);
    }
  }

  function updateShaderSourceCode(presetKey) {
    const p = window.GradTrackShader.PRESETS[presetKey];
    if (p) {
      document.getElementById("shaderSourceViewer").textContent = p.fragment;
    }
  }

  function bindBrowserAndShaderEvents() {
    document.getElementById("toggleNewFileBtn").addEventListener("click", () => {
      document.getElementById("newFileForm").classList.toggle("hidden");
    });

    document.getElementById("newFileForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      const folder = document.getElementById("newFileFolder").value;
      const filename = document.getElementById("newFileName").value.trim();
      const content = document.getElementById("newFileContent").value;
      try {
        const res = await window.GradTrackAPI.createBrowserFile(folder, filename, content);
        showToast("تم إنشاء الملف بنجاح: " + res.path);
        document.getElementById("newFileForm").reset();
        document.getElementById("newFileForm").classList.add("hidden");
        await loadProjectBrowserTree();
        openBrowserFile(res.path);
      } catch (err) {
        showToast("خطأ: " + err.message);
      }
    });

    document.getElementById("shaderPresetSelect").addEventListener("change", (e) => {
      const key = e.target.value;
      if (window.GradTrackShader.studioRunner) {
        window.GradTrackShader.studioRunner.setPreset(key);
      }
      if (window.GradTrackShader.bgRunner) {
        window.GradTrackShader.bgRunner.setPreset(key);
      }
      updateShaderSourceCode(key);
    });

    document.getElementById("shaderSpeedRange").addEventListener("input", (e) => {
      const v = parseFloat(e.target.value);
      document.getElementById("shaderSpeedVal").textContent = v.toFixed(1);
      if (window.GradTrackShader.studioRunner) window.GradTrackShader.studioRunner.speed = v;
    });

    document.getElementById("shaderIntensityRange").addEventListener("input", (e) => {
      const v = parseFloat(e.target.value);
      document.getElementById("shaderIntensityVal").textContent = v.toFixed(1);
      if (window.GradTrackShader.studioRunner) window.GradTrackShader.studioRunner.intensity = v;
    });
  }

  // ---------------- 6. Chatbot ----------------
  function initChatWelcome() {
    const msgs = document.getElementById("chatMessages");
    msgs.innerHTML = "";
    appendChatMessage(
      `مرحباً يا ${state.user.full_name}! 👋 أنا شات بوت GradTrack. اسألني عن نسبة إنجازك، الوقت المتبقي، الخطوة التالية، أو ملاحظات المشرف.`,
      "bot"
    );
    renderChatSuggestions([
      "كم أنجزت من المشروع؟",
      "كم باقي من الوقت؟",
      "ما هي الخطوة التالية؟",
      "ما هي ملاحظات المشرف؟",
    ]);
  }

  function openChatDrawer() {
    document.getElementById("chatDrawer").classList.remove("hidden");
    document.getElementById("chatInput").focus();
  }

  function appendChatMessage(text, sender) {
    const msgs = document.getElementById("chatMessages");
    const div = document.createElement("div");
    div.className = `chat-msg ${sender}`;
    div.textContent = text;
    msgs.appendChild(div);
    msgs.scrollTop = msgs.scrollHeight;
  }

  function renderChatSuggestions(list) {
    const wrap = document.getElementById("chatSuggestions");
    wrap.innerHTML = (list || [])
      .map((q) => `<button type="button" class="chip-btn">${escapeHtml(q)}</button>`)
      .join("");
    wrap.querySelectorAll(".chip-btn").forEach((btn) => {
      btn.addEventListener("click", () => sendChat(btn.textContent));
    });
  }

  async function sendChat(text) {
    const clean = text.trim();
    if (!clean) return;
    appendChatMessage(clean, "user");
    try {
      const res = await window.GradTrackAPI.sendChatbotMessage(clean, state.activeProjectId);
      appendChatMessage(res.reply, "bot");
      if (res.suggestions) renderChatSuggestions(res.suggestions);
    } catch (err) {
      appendChatMessage("تعذر الاتصال بالشات بوت: " + err.message, "bot");
    }
  }

  function bindChatbotEvents() {
    document.getElementById("chatFab").addEventListener("click", () => {
      document.getElementById("chatDrawer").classList.toggle("hidden");
    });
    document.getElementById("closeChatBtn").addEventListener("click", () => {
      document.getElementById("chatDrawer").classList.add("hidden");
    });
    document.getElementById("chatForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const inp = document.getElementById("chatInput");
      const val = inp.value;
      inp.value = "";
      sendChat(val);
    });
  }

  document.addEventListener("DOMContentLoaded", boot);
})();


==================== static/js/charts.js ====================

/**
 * محرك رسوم بيانية خفيف بدون مكتبات خارجية (Canvas 2D)
 * يعرض مخطط دائري لنسبة الإنجاز ومخطط أعمدة لتقدم المراحل
 */
window.GradTrackCharts = {
  drawProgressRing(canvasId, percent, completed, total) {
    const canvas = document.getElementById(canvasId);
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    const dpr = window.devicePixelRatio || 1;
    const size = 200;
    canvas.width = size * dpr;
    canvas.height = size * dpr;
    canvas.style.width = size + "px";
    canvas.style.height = size + "px";
    ctx.scale(dpr, dpr);

    const cx = size / 2;
    const cy = size / 2;
    const r = 74;
    const lineW = 16;

    ctx.clearRect(0, 0, size, size);

    // Background track
    ctx.beginPath();
    ctx.arc(cx, cy, r, 0, Math.PI * 2);
    ctx.strokeStyle = "rgba(148, 163, 184, 0.18)";
    ctx.lineWidth = lineW;
    ctx.stroke();

    // Progress arc
    const startAngle = -Math.PI / 2;
    const endAngle = startAngle + (Math.PI * 2 * Math.max(0, Math.min(100, percent))) / 100;
    const grad = ctx.createLinearGradient(0, 0, size, size);
    if (percent === 0) {
      grad.addColorStop(0, "#f43f5e");
      grad.addColorStop(1, "#f59e0b");
    } else {
      grad.addColorStop(0, "#38bdf8");
      grad.addColorStop(1, "#10b981");
    }

    ctx.beginPath();
    ctx.arc(cx, cy, r, startAngle, endAngle);
    ctx.strokeStyle = grad;
    ctx.lineWidth = lineW;
    ctx.lineCap = "round";
    ctx.stroke();

    // Center text
    ctx.fillStyle = "#f8fafc";
    ctx.font = "bold 28px Tajawal, Segoe UI, sans-serif";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(`${percent}%`, cx, cy - 8);

    ctx.fillStyle = "#94a3b8";
    ctx.font = "600 13px Tajawal, Segoe UI, sans-serif";
    ctx.fillText(`${completed} / ${total} مهام`, cx, cy + 20);
  },

  drawStageBars(canvasId, stages) {
    const canvas = document.getElementById(canvasId);
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    const dpr = window.devicePixelRatio || 1;
    const w = Math.max(320, canvas.parentElement.clientWidth - 20);
    const h = 210;
    canvas.width = w * dpr;
    canvas.height = h * dpr;
    canvas.style.width = w + "px";
    canvas.style.height = h + "px";
    ctx.scale(dpr, dpr);

    ctx.clearRect(0, 0, w, h);
    if (!stages || stages.length === 0) return;

    const padX = 24;
    const padBottom = 42;
    const padTop = 24;
    const chartH = h - padBottom - padTop;
    const colW = (w - padX * 2) / stages.length;
    const barW = Math.min(48, colW * 0.52);

    stages.forEach((st, idx) => {
      const x = padX + idx * colW + (colW - barW) / 2;
      const barH = Math.max(6, (st.percent / 100) * chartH);
      const y = padTop + (chartH - barH);

      // Track
      ctx.fillStyle = "rgba(148, 163, 184, 0.14)";
      ctx.beginPath();
      ctx.roundRect(x, padTop, barW, chartH, 8);
      ctx.fill();

      // Fill
      const grad = ctx.createLinearGradient(0, padTop, 0, padTop + chartH);
      grad.addColorStop(0, st.percent >= 80 ? "#10b981" : "#38bdf8");
      grad.addColorStop(1, "#0284c7");
      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.roundRect(x, y, barW, barH, 8);
      ctx.fill();

      // Percent label
      ctx.fillStyle = "#e2e8f0";
      ctx.font = "bold 12px Tajawal, Segoe UI, sans-serif";
      ctx.textAlign = "center";
      ctx.fillText(`${Math.round(st.percent)}%`, x + barW / 2, y - 8);

      // Stage label
      ctx.fillStyle = "#94a3b8";
      ctx.font = "600 11px Tajawal, Segoe UI, sans-serif";
      const label = st.stage.length > 13 ? st.stage.slice(0, 12) + "…" : st.stage;
      ctx.fillText(label, x + barW / 2, h - 14);
    });
  },
};


==================== static/js/shader.js ====================

/**
 * GradTrack WebGL / GLSL Shader Engine
 * يدير:
 * 1) خلفية تفاعلية ذكية تستجيب لحركة المؤشر ونسبة إنجاز المشروع (u_progress)
 * 2) مختبر معاينة Shader مدمج بـ 3 أنماط GLSL قابلة للتحكم المباشر
 */

const VERTEX_SHADER_SRC = `
attribute vec2 a_position;
void main() {
  gl_Position = vec4(a_position, 0.0, 1.0);
}
`;

const SHADER_PRESETS = {
  aurora: {
    name: "موجات الشبكة العصبية (Neural Aurora)",
    fragment: `precision mediump float;
uniform vec2 u_resolution;
uniform float u_time;
uniform vec2 u_mouse;
uniform float u_progress;
uniform float u_speed;
uniform float u_intensity;

void main() {
  vec2 uv = (gl_FragCoord.xy - 0.5 * u_resolution.xy) / min(u_resolution.x, u_resolution.y);
  vec2 m = (u_mouse - 0.5) * 0.7;
  float t = u_time * (0.45 * u_speed);

  float w1 = sin(uv.x * 3.8 + t + m.x * 2.6) * cos(uv.y * 3.1 - t * 0.75 + m.y * 2.2);
  float w2 = sin(uv.x * 7.2 - t * 1.1) * 0.35;
  float ribbon = 0.065 / (abs(uv.y + w1 * 0.28 + w2 * 0.14) + 0.075);

  vec3 lowCol = vec3(0.95, 0.25, 0.42);
  vec3 midCol = vec3(0.12, 0.65, 0.98);
  vec3 highCol = vec3(0.08, 0.88, 0.62);
  vec3 accent = u_progress < 0.5
    ? mix(lowCol, midCol, u_progress * 2.0)
    : mix(midCol, highCol, (u_progress - 0.5) * 2.0);

  vec3 bg = vec3(0.03, 0.05, 0.11);
  vec3 col = bg + accent * ribbon * (0.48 * u_intensity);
  col += vec3(0.18, 0.10, 0.35) * (0.25 + 0.25 * sin(uv.x * 2.0 - t));
  gl_FragColor = vec4(col, 1.0);
}`
  },
  plasma: {
    name: "بلازما الطاقة الكمّية (Quantum Plasma)",
    fragment: `precision mediump float;
uniform vec2 u_resolution;
uniform float u_time;
uniform vec2 u_mouse;
uniform float u_progress;
uniform float u_speed;
uniform float u_intensity;

void main() {
  vec2 uv = gl_FragCoord.xy / u_resolution.xy;
  vec2 p = uv * 2.0 - 1.0;
  p.x *= u_resolution.x / max(u_resolution.y, 1.0);
  float t = u_time * 0.8 * u_speed;

  float v = sin(p.x * 4.5 + t);
  v += sin((p.y * 4.5 + t) * 0.85);
  v += sin((p.x * 3.2 + p.y * 3.2 + t) * 0.9);
  vec2 c = p + vec2(sin(t * 0.5), cos(t * 0.6)) * 0.6 - (u_mouse - 0.5);
  v += sin(length(c) * 7.0 - t * 1.4);

  vec3 col = vec3(
    0.5 + 0.5 * sin(v + 0.0 + u_progress * 2.0),
    0.5 + 0.5 * sin(v + 2.1),
    0.5 + 0.5 * sin(v + 4.2)
  );
  col = mix(vec3(0.04, 0.07, 0.14), col, 0.52 * u_intensity);
  gl_FragColor = vec4(col, 1.0);
}`
  },
  cybergrid: {
    name: "تضاريس الشبكة الرقمية (Cyber Grid)",
    fragment: `precision mediump float;
uniform vec2 u_resolution;
uniform float u_time;
uniform vec2 u_mouse;
uniform float u_progress;
uniform float u_speed;
uniform float u_intensity;

void main() {
  vec2 uv = (gl_FragCoord.xy - 0.5 * u_resolution.xy) / min(u_resolution.x, u_resolution.y);
  float t = u_time * 0.9 * u_speed;

  float depth = 1.0 / (abs(uv.y + 0.15) + 0.22);
  vec2 gridUv = vec2(uv.x * depth + (u_mouse.x - 0.5) * 1.5, depth + t * 1.5);
  vec2 gv = abs(fract(gridUv * 0.8) - 0.5);
  float line = smoothstep(0.46, 0.495, max(gv.x, gv.y));

  vec3 lineCol = mix(vec3(0.22, 0.74, 0.98), vec3(0.10, 0.90, 0.65), u_progress);
  vec3 bg = vec3(0.02, 0.04, 0.09);
  float horizon = exp(-abs(uv.y + 0.15) * 6.0);

  vec3 col = bg + lineCol * line * 0.7 * u_intensity + vec3(0.45, 0.20, 0.85) * horizon * 0.45;
  gl_FragColor = vec4(col, 1.0);
}`
  }
};

class ShaderRunner {
  constructor(canvas, presetKey = "aurora") {
    this.canvas = canvas;
    this.gl = canvas ? (canvas.getContext("webgl") || canvas.getContext("experimental-webgl")) : null;
    this.presetKey = presetKey;
    this.progress = 0.62;
    this.speed = 1.0;
    this.intensity = 1.0;
    this.mouse = [0.5, 0.5];
    this.startTime = performance.now();
    this.rafId = null;
    this.program = null;
    this.uniforms = {};

    if (this.gl) {
      this._initGeometry();
      this.setPreset(presetKey);
      this._bindResize();
      this.start();
    }
  }

  _initGeometry() {
    const gl = this.gl;
    const buffer = gl.createBuffer();
    gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
    gl.bufferData(
      gl.ARRAY_BUFFER,
      new Float32Array([-1, -1, 1, -1, -1, 1, -1, 1, 1, -1, 1, 1]),
      gl.STATIC_DRAW
    );
    this.buffer = buffer;
  }

  _compile(type, source) {
    const gl = this.gl;
    const shader = gl.createShader(type);
    gl.shaderSource(shader, source);
    gl.compileShader(shader);
    if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
      console.error("Shader compile error:", gl.getShaderInfoLog(shader));
      gl.deleteShader(shader);
      return null;
    }
    return shader;
  }

  setPreset(presetKey) {
    if (!this.gl || !SHADER_PRESETS[presetKey]) return;
    this.presetKey = presetKey;
    const gl = this.gl;
    const vs = this._compile(gl.VERTEX_SHADER, VERTEX_SHADER_SRC);
    const fs = this._compile(gl.FRAGMENT_SHADER, SHADER_PRESETS[presetKey].fragment);
    if (!vs || !fs) return;

    const prog = gl.createProgram();
    gl.attachShader(prog, vs);
    gl.attachShader(prog, fs);
    gl.linkProgram(prog);
    if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) {
      console.error("Program link error:", gl.getProgramInfoLog(prog));
      return;
    }
    if (this.program) gl.deleteProgram(this.program);
    this.program = prog;
    gl.useProgram(prog);

    gl.bindBuffer(gl.ARRAY_BUFFER, this.buffer);
    const posLoc = gl.getAttribLocation(prog, "a_position");
    gl.enableVertexAttribArray(posLoc);
    gl.vertexAttribPointer(posLoc, 2, gl.FLOAT, false, 0, 0);

    this.uniforms = {
      resolution: gl.getUniformLocation(prog, "u_resolution"),
      time: gl.getUniformLocation(prog, "u_time"),
      mouse: gl.getUniformLocation(prog, "u_mouse"),
      progress: gl.getUniformLocation(prog, "u_progress"),
      speed: gl.getUniformLocation(prog, "u_speed"),
      intensity: gl.getUniformLocation(prog, "u_intensity"),
    };
  }

  _bindResize() {
    const resize = () => {
      if (!this.canvas || !this.gl) return;
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      const w = Math.max(1, Math.floor(this.canvas.clientWidth * dpr));
      const h = Math.max(1, Math.floor(this.canvas.clientHeight * dpr));
      if (this.canvas.width !== w || this.canvas.height !== h) {
        this.canvas.width = w;
        this.canvas.height = h;
      }
    };
    resize();
    window.addEventListener("resize", resize);
    this._resizeFn = resize;
  }

  start() {
    const render = () => {
      if (this.gl && this.program) {
        if (this._resizeFn) this._resizeFn();
        const gl = this.gl;
        gl.viewport(0, 0, this.canvas.width, this.canvas.height);
        gl.useProgram(this.program);
        const elapsed = (performance.now() - this.startTime) / 1000.0;
        gl.uniform2f(this.uniforms.resolution, this.canvas.width, this.canvas.height);
        gl.uniform1f(this.uniforms.time, elapsed);
        gl.uniform2f(this.uniforms.mouse, this.mouse[0], this.mouse[1]);
        gl.uniform1f(this.uniforms.progress, this.progress);
        gl.uniform1f(this.uniforms.speed, this.speed);
        gl.uniform1f(this.uniforms.intensity, this.intensity);
        gl.drawArrays(gl.TRIANGLES, 0, 6);
      }
      this.rafId = requestAnimationFrame(render);
    };
    this.rafId = requestAnimationFrame(render);
  }
}

window.GradTrackShader = {
  PRESETS: SHADER_PRESETS,
  bgRunner: null,
  studioRunner: null,

  initBackground() {
    const canvas = document.getElementById("bgShaderCanvas");
    if (!canvas) return;
    this.bgRunner = new ShaderRunner(canvas, "aurora");
    window.addEventListener("mousemove", (e) => {
      if (this.bgRunner) {
        this.bgRunner.mouse = [e.clientX / window.innerWidth, 1.0 - e.clientY / window.innerHeight];
      }
    });
  },

  setGlobalProgress(pct) {
    const val = Math.max(0, Math.min(1, (pct || 0) / 100));
    if (this.bgRunner) this.bgRunner.progress = val;
    if (this.studioRunner) this.studioRunner.progress = val;
  },

  initStudio() {
    const canvas = document.getElementById("studioShaderCanvas");
    if (!canvas || this.studioRunner) return;
    this.studioRunner = new ShaderRunner(canvas, "aurora");
    canvas.addEventListener("mousemove", (e) => {
      const rect = canvas.getBoundingClientRect();
      this.studioRunner.mouse = [
        (e.clientX - rect.left) / rect.width,
        1.0 - (e.clientY - rect.top) / rect.height,
      ];
    });
