// components/PlacementForm.jsx
'use client';
import { useState } from 'react';

const QUESTIONS = [
  { id: 1, text: 'Which of the following best describes the main source of energy for stars like the Sun?', options: ['Gravitational collapse', 'Nuclear fusion of hydrogen into helium', 'Chemical combustion', 'Radioactive decay'] },
  { id: 2, text: 'A light-year is approximately:', options: ['3.0 × 10^5 km', '3.0 × 10^8 m', '9.46 × 10^{12} km', '1.50 × 10^8 km'] },
  { id: 3, text: 'Which planet has the shortest orbital period around the Sun?', options: ['Earth', 'Venus', 'Mercury', 'Mars'] },
  { id: 4, text: 'The gravitational force between two 1 kg masses separated by 1 meter is approximately (G = 6.67 × 10^-11):', options: ['6.67 × 10^-9 N', '6.67 × 10^-11 N', '1.00 N', '9.81 N'] },
  { id: 5, text: 'An astronaut weighs 800 N on Earth. What would be her weight on Mars (g=3.7 m/s²)?', options: ['200 N', '302 N', '550 N', '800 N'] },
  { id: 6, text: 'If r increases in T = 2π√(r^3/GM), what happens to the orbital period T?', options: ['It decreases', 'It stays constant', 'It increases', 'It becomes zero'] },
  { id: 7, text: 'A photon has a wavelength of 600 nm. What is its frequency? (c = 3.0 × 10^8 m/s)', options: ['5.0 × 10^14 Hz', '2.0 × 10^6 Hz', '3.0 × 10^8 Hz', '6.0 × 10^7 Hz'] },
  { id: 8, text: "A star's peak wavelength is 500 nm. Using Wien's law (λ_max T = 2.9×10^-3 m·K), estimate its surface temperature.", options: ['3,000 K', '5,800 K', '10,000 K', '15,000 K'] },
  { id: 9, text: 'Which change makes it harder to escape a planet’s gravity (v_e = √(2GM/R))?', options: ["Decreasing the planet's mass", "Increasing the planet's radius", "Decreasing the planet's radius", 'Both A and B'] },
  { id: 10, text: 'A galaxy’s recessional velocity is 3.0×10^4 km/s. Using H0 = 70 km/s/Mpc, estimate its distance d = v/H0.', options: ['100 Mpc', '200 Mpc', '400 Mpc', '600 Mpc'] },
];

const CORRECT_INDEX = {1:1,2:2,3:2,4:1,5:1,6:2,7:0,8:1,9:2,10:2};

export default function PlacementForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [answers, setAnswers] = useState({});
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState(null);

  function calcScore() {
    return QUESTIONS.reduce((acc, q) => (answers[q.id] === CORRECT_INDEX[q.id] ? acc + 1 : acc), 0);
  }

  function inferLevel(score) {
    if (score <= 3) return 'Beginner';
    if (score <= 6) return 'Intermediate';
    if (score <= 8) return 'Advanced';
    return 'Expert';
  }

  async function handleSubmit(e) {
    e.preventDefault();
    setMessage(null);
    if (!name.trim() || !email.trim()) return setMessage({ type:'error', text: 'Please fill name and email.'});
    if (Object.keys(answers).length < QUESTIONS.length) return setMessage({ type:'error', text: 'Please answer all questions.'});

    const score = calcScore();
    const level = inferLevel(score);

    const payload = {
      name, email, score, level,
      // convert answers to array of chosen option text for nicer email
      answers: QUESTIONS.map(q => ({
        id: q.id,
        question: q.text,
        selectedIndex: answers[q.id],
        selectedText: q.options[answers[q.id]]
      }))
    };

    setLoading(true);
    try {
      const res = await fetch('/api/sendEmail', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });
      const json = await res.json();
      if (!res.ok) throw new Error(json?.error || 'Send failed');
      setMessage({ type:'success', text: 'Submission received! Check your email shortly.'});
      // optionally reset
      // setName(''); setEmail(''); setAnswers({});
    } catch (err) {
      console.error(err);
      setMessage({ type:'error', text: 'Failed to submit. Try again later.'});
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit} className="max-w-3xl mx-auto p-6 bg-white text-black rounded-2xl shadow">
      <h2 className="text-2xl font-bold mb-4">Astrophysics Placement Test</h2>

      <div className="grid md:grid-cols-2 gap-4 mb-4">
        <input className="p-3 border rounded" placeholder="Full name" value={name} onChange={e=>setName(e.target.value)} />
        <input className="p-3 border rounded" placeholder="Email" type="email" value={email} onChange={e=>setEmail(e.target.value)} />
      </div>

      <div className="space-y-4">
        {QUESTIONS.map(q => (
          <fieldset key={q.id} className="p-4 border rounded">
            <legend className="font-medium mb-2">{q.id}. {q.text}</legend>
            <div className="grid gap-2">
              {q.options.map((opt, idx) => (
                <label key={idx} className="flex items-center gap-3 cursor-pointer">
                  <input
                    type="radio"
                    name={`q-${q.id}`}
                    checked={answers[q.id] === idx}
                    onChange={() => setAnswers(prev => ({...prev, [q.id]: idx}))}
                    className="accent-black"
                  />
                  <span>{opt}</span>
                </label>
              ))}
            </div>
          </fieldset>
        ))}
      </div>

      <div className="flex items-center justify-between mt-6">
        <div>
          {message && (
            <p className={`text-sm ${message.type === 'error' ? 'text-red-600' : 'text-green-700'}`}>{message.text}</p>
          )}
        </div>
        <button type="submit" disabled={loading} className="bg-black text-white px-6 py-2 rounded-xl">
          {loading ? 'Sending...' : 'Submit'}
        </button>
      </div>
    </form>
  );
}
