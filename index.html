import React, { useState, useMemo } from "react";

// Teacher Dashboard - Single-file React demo
// Tailwind classes are used for styling (assumes Tailwind is set up in the project).

const MOCK_STUDENTS = [
  {
    id: 1,
    name: "Иван Петров",
    photo: "",
    achievements: [
      { title: "Олимпиада по программированию", year: 2022, result: "2 место" },
      { title: "HackRU", year: 2023, result: "Участник" }
    ],
    tests: {
      psych: "Интроверт с сильной концентрацией и аналитическим складом ума.",
      soft: { Communication: 8, Teamwork: 9, Leadership: 7, Creativity: 6 },
      hard: [{ name: "Python", level: "Продвинутый" }, { name: "SQL", level: "Средний" }]
    },
    grades: [
      { module: "Математика", date: "2023-04-12", grade: 4 },
      { module: "Алгоритмы", date: "2023-06-22", grade: 5 }
    ],
    hackathons: [
      {
        id: "h1",
        title: "Цифровой прорыв 2023",
        date: "2023-10-01",
        dateLabel: "Октябрь 2023",
        case: "Система рекомендаций для городской мобильности",
        role: "Frontend-разработчик",
        score: 8.5,
        jury: {
          involvement: "Активно участвовал в процессе, проявлял инициативу.",
          quality: "Код аккуратный, UI/UX на хорошем уровне.",
          qna: "Отвечал уверенно, четко формулировал мысли."
        }
      },
      {
        id: "h2",
        title: "VK Hackathon",
        date: "2022-05-01",
        dateLabel: "Май 2022",
        case: "Аналитическая панель метрик для сообщества",
        role: "Аналитик данных",
        score: 7.0,
        jury: {
          involvement: "Хорошая вовлеченность в задачу.",
          quality: "Аналитика полезная, но требовала доработки.",
          qna: "Отвечал по делу, иногда терял нить при сложных вопросах."
        }
      }
    ]
  },
  {
    id: 2,
    name: "Мария Сидорова",
    photo: "",
    achievements: [],
    tests: { psych: "Экстраверт, высокая мотивация к командной работе.", soft: { Communication: 9, Teamwork: 9, Leadership: 8, Creativity: 7 }, hard: [{ name: "JavaScript", level: "Продвинутый" }] },
    grades: [],
    hackathons: []
  }
];

function StarRating({ value, max = 10 }) {
  const stars = Math.round((value / max) * 5);
  return (
    <div className="flex items-center gap-1">
      {[...Array(5)].map((_, i) => (
        <svg key={i} className={`w-4 h-4 ${i < stars ? "text-yellow-400" : "text-[#4b0082]"}`} viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
          <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.293a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.293c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.176 0l-2.8 2.034c-.784.57-1.84-.197-1.54-1.118l1.07-3.293a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.462a1 1 0 00.95-.69l1.07-3.293z" />
        </svg>
      ))}
      <span className="ml-2 font-semibold">{value}/{max}</span>
    </div>
  );
}

export default function App() {
  const [page, setPage] = useState("login");
  const [selected, setSelected] = useState(null);
  const [activeTab, setActiveTab] = useState("achievements");
  const [query, setQuery] = useState("");
  const [showError, setShowError] = useState(false);
  const [openReviews, setOpenReviews] = useState({});

  const students = useMemo(() => MOCK_STUDENTS, []);

  function login(e) {
    e?.preventDefault();
    // demo auth: accept any non-empty
    setShowError(false);
    const form = e?.target;
    const loginVal = form?.login?.value || "";
    const passVal = form?.password?.value || "";
    if (!loginVal || !passVal) {
      setShowError(true);
      return;
    }
    setPage("group");
  }

  function openProfile(s) {
    setSelected(s);
    setActiveTab("achievements");
    setPage("profile");
  }

  function toggleReview(hackId) {
    setOpenReviews((prev) => ({ ...prev, [hackId]: !prev[hackId] }));
  }

  const filtered = students.filter((s) => s.name.toLowerCase().includes(query.toLowerCase()));

  return (
    <div className="w-full min-h-screen" style={{ background: "#f8f7ff" }}>
      {/* Login */}
      {page === "login" && (
        <div className="flex items-center justify-center w-full h-screen" style={{ background: "#8A2BE2" }}>
          <form onSubmit={login} className="bg-[#eae4ff] p-8 rounded-2xl shadow-xl w-96 text-white">
            <h2 className="text-2xl font-bold text-center mb-6">Вход в личный кабинет</h2>

            <label className="block text-sm font-medium mb-1">Логин или Email</label>
            <input name="login" type="text" placeholder="ivan@example.com" className="w-full p-2 border rounded mb-3 bg-[#f8f7ff] text-[#4b0082]" />

            <label className="block text-sm font-medium mb-1">Пароль</label>
            <input name="password" type="password" placeholder="••••••••" className="w-full p-2 border rounded mb-4 bg-[#f8f7ff] text-[#4b0082]" />

            {showError && <div className="text-red-600 text-sm mb-2">Неверный логин или пароль</div>}

            <button type="submit" className="w-full bg-[#8a2be2] text-white p-2 rounded-xl">Войти</button>

            <div className="mt-3 text-center">
              <a className="text-sm text-[#9370db] underline" href="#">Забыли пароль?</a>
            </div>
          </form>
        </div>
      )}

      {/* Group */}
      {page === "group" && (
        <div className="p-6 min-h-screen">
          <div className="flex justify-between items-center mb-6">
            <h1 className="text-3xl font-bold text-[#4b0082]">Группа ТОП-101Б</h1>
            <button onClick={() => setPage("login")} className="bg-[#8a2be2] text-white px-4 py-2 rounded-xl">Выйти</button>
          </div>

          <div className="mb-4 flex items-center gap-4">
            <h2 className="text-2xl font-semibold text-[#4b0082]">Список студентов</h2>
            <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Поиск по имени" className="ml-auto p-2 border rounded w-64 bg-[#eae4ff] text-[#4b0082]" />
          </div>

          <div className="grid gap-4 max-w-3xl">
            {filtered.map((s) => (
              <div key={s.id} className="bg-[#eae4ff] p-4 rounded-2xl shadow flex items-center cursor-pointer hover:shadow-lg" onClick={() => openProfile(s)}>
                <div className="w-16 h-16 bg-[#9370db] rounded-full flex items-center justify-center font-semibold text-xl mr-4 text-white">{s.name.split(" ")[0][0]}</div>
                <div className="flex-1">
                  <div className="flex justify-between items-center">
                    <div>
                      <a className="text-xl font-semibold underline text-[#4b0082]">{s.name}</a>
                      <div className="text-sm text-[#4b0082]">Студент курса — оценка: {s.grades.length ? (s.grades.reduce((a,b)=>a+b.grade,0)/s.grades.length).toFixed(2) : "—"}</div>
                    </div>
                    <div className="flex gap-2">
                      <button className="text-sm px-3 py-1 border rounded bg-[#8a2be2] text-white">Профиль</button>
                      <div className="flex items-center gap-2">
                        <button title="Достижения" className="p-2 bg-[#8a2be2] rounded text-white">🏆</button>
                        <button title="Тесты" className="p-2 bg-[#8a2be2] rounded text-white">📊</button>
                        <button title="Успеваемость" className="p-2 bg-[#8a2be2] rounded text-white">📋</button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      )}

      {/* Profile */}
      {page === "profile" && selected && (
        <div className="p-6 min-h-screen">
          <div className="mb-6">
            <button onClick={() => setPage("group")} className="text-[#8a2be2] underline">← Назад к списку группы</button>
          </div>

          <div className="flex items-center mb-6 bg-[#eae4ff] p-4 rounded-2xl shadow">
            <div className="w-24 h-24 bg-[#9370db] rounded-full flex items-center justify-center font-semibold text-2xl mr-4 text-white">{selected.name.split(" ")[0][0]}</div>
            <div>
              <h1 className="text-3xl font-bold text-[#4b0082]">{selected.name}</h1>
              <div className="text-[#4b0082]">Курс: 2 • Email: demo@example.com</div>
            </div>
          </div>

          <div className="bg-[#eae4ff] p-4 rounded-2xl shadow mb-6">
            <div className="flex gap-4">
              <button onClick={() => setActiveTab("achievements")} className={`px-4 py-2 rounded-xl ${activeTab === "achievements" ? "bg-[#8a2be2] text-white" : "bg-[#eae4ff] text-[#4b0082]"}`}>Достижения</button>
              <button onClick={() => setActiveTab("tests")} className={`px-4 py-2 rounded-xl ${activeTab === "tests" ? "bg-[#8a2be2] text-white" : "bg-[#eae4ff] text-[#4b0082]"}`}>Тесты</button>
              <button onClick={() => setActiveTab("grades")} className={`px-4 py-2 rounded-xl ${activeTab === "grades" ? "bg-[#8a2be2] text-white" : "bg-[#eae4ff] text-[#4b0082]"}`}>Успеваемость</button>
              <button onClick={() => setActiveTab("hackathons")} className={`px-4 py-2 rounded-xl ${activeTab === "hackathons" ? "bg-[#8a2be2] text-white" : "bg-[#eae4ff] text-[#4b0082]"}`}>Хакатоны</button>
            </div>
          </div>

          {/* Achievements */}
          {activeTab === "achievements" && (
            <div className="bg-[#eae4ff] p-6 rounded-2xl shadow mb-6">
              <h2 className="text-2xl font-bold mb-4 text-[#4b0082]">Личные достижения</h2>
              {selected.achievements.length ? (
                <ul className="list-disc pl-6 text-[#4b0082]">
                  {selected.achievements.map((a, idx) => (
                    <li key={idx}>{a.title} — {a.year} ({a.result})</li>
                  ))}
                </ul>
              ) : (
                <div className="text-[#4b0082]">Пока нет достижений.</div>
              )}
            </div>
          )}

          {/* Tests */}
          {activeTab === "tests" && (
            <div className="bg-[#eae4ff] p-6 rounded-2xl shadow mb-6">
              <h2 className="text-2xl font-bold mb-4 text-[#4b0082]">Результаты тестирований</h2>

              <div className="mb-4">
                <h3 className="font-semibold text-[#4b0082]">Психологический портрет</h3>
                <p className="text-[#4b0082]">{selected.tests.psych}</p>
              </div>

              <div className="mb-4">
                <h3 className="font-semibold text-[#4b0082]">Soft Skills</h3>
                <div className="grid grid-cols-2 gap-4 mt-2 max-w-md">
                  {Object.entries(selected.tests.soft).map(([k, v]) => (
                    <div key={k} className="bg-[#f8f7ff] p-3 rounded">
                      <div className="flex justify-between text-sm mb-2 text-[#4b0082]"><span>{k}</span><span>{v}/10</span></div>
                      <div className="w-full bg-[#eae4ff] h-2 rounded overflow-hidden"><div style={{ width: `${(v/10)*100}%` }} className="h-2 rounded bg-[#8a2be2]"></div></div>
                    </div>
                  ))}
                </div>
              </div>

              <div>
                <h3 className="font-semibold text-[#4b0082]">Hard Skills</h3>
                <ul className="list-disc pl-6 mt-2 text-[#4b0082]">
                  {selected.tests.hard.map((h, i) => <li key={i}>{h.name}: {h.level}</li>)}
                </ul>
              </div>
            </div>
          )}

          {/* Grades */}
          {activeTab === "grades" && (
            <div className="bg-[#eae4ff] p-6 rounded-2xl shadow mb-6">
              <h2 className="text-2xl font-bold mb-4 text-[#4b0082]">Успеваемость</h2>
              {selected.grades.length ? (
                <table className="w-full text-left text-[#4b0082]">
                  <thead>
                    <tr className="border-b"><th className="py-2">Модуль</th><th>Дата</th><th>Оценка</th></tr>
                  </thead>
                  <tbody>
                    {selected.grades.map((g, i) => (
                      <tr key={i} className="border-b"><td className="py-2">{g.module}</td><td>{g.date}</td><td>{g.grade}</td></tr>
                    ))}
                  </tbody>
                </table>
              ) : (
                <div className="text-[#4b0082]">Нет данных об успеваемости.</div>
              )}

              <div className="mt-4 font-semibold text-[#4b0082]">Средний балл: {selected.grades.length ? (selected.grades.reduce((a,b)=>a+b.grade,0)/selected.grades.length).toFixed(2) : "—"}</div>
            </div>
          )}

          {/* Hackathons */}
          {activeTab === "hackathons" && (
            <div className="bg-[#eae4ff] p-6 rounded-2xl shadow mb-6">
              <div className="flex justify-between items-center mb-4">
                <h2 className="text-2xl font-bold text-[#4b0082]">Хакатоны</h2>
                <div className="text-sm text-[#4b0082]">{selected.hackathons.length} найдено</div>
              </div>

              {selected.hackathons.length === 0 && (
                <div className="text-[#4b0082]">Студент еще не участвовал в хакатонах</div>
              )}

              <div className="space-y-4">
                {selected.hackathons
                  .slice()
                  .sort((a, b) => new Date(b.date).getTime() - new Date(a.date).getTime())
                  .map((h) => (
                    <div key={h.id} className="border rounded p-4 bg-[#f8f7ff]">
                      <div className="flex justify-between items-start">
                        <div>
                          <div className="text-lg font-semibold text-[#4b0082]">{h.title}</div>
                          <div className="text-sm text-[#4b0082]">{h.dateLabel || h.date} • {h.role}</div>
                          <div className="mt-2 text-sm text-[#4b0082]">Кейс: <span className="font-medium">{h.case}</span></div>
                        </div>

                        <div className="flex flex-col items-end">
                          <StarRating value={h.score} max={10} />
                          <button type="button" className="mt-2 text-sm underline text-[#4b0082]" onClick={(e) => { e.stopPropagation(); toggleReview(h.id); }}>Показать отзыв</button>
                        </div>
                      </div>

                      {openReviews[h.id] && (
                        <div className="mt-4">
                          <div className="text-sm mb-2 text-[#4b0082]"><strong>Вовлеченность:</strong> {h.jury.involvement}</div>
                          <div className="text-sm mb-2 text-[#4b0082]"><strong>Качество работы:</strong> {h.jury.quality}</div>
                          <div className="text-sm text-[#4b0082]"><strong>Умение отвечать на вопросы:</strong> {h.jury.qna}</div>
                        </div>
                      )}
                    </div>
                  ))}
              </div>

              {/* Load more / pagination placeholder */}
              {selected.hackathons.length > 4 && (
                <div className="mt-4 text-center">
                  <button type="button" className="px-4 py-2 border rounded bg-[#8a2be2] text-white">Загрузить еще</button>
                </div>
              )}
            </div>
          )}
        </div>
      )}

    </div>
  );
}
