# hospital-management-system
hospital-management-system/
├── .github/workflows/       # Automated CI/CD testing pipelines
├── backend/                 # Python FastAPI Backend
│   ├── app/
│   │   ├── database.py      # PostgreSQL connection configuration
│   │   ├── models.py        # SQLAlchemy database schemas (UML classes)
│   │   ├── main.py          # FastAPI application entrypoint
│   │   └── requirements.txt # Python backend dependencies
├── frontend/                # React / TypeScript Frontend
│   ├── src/
│   │   ├── components/      # UI Elements (Appointment Cards, Patient Forms)
│   │   ├── App.tsx          # Main View router
│   │   └── package.json     # Node.js dependencies
├── README.md                # System overview and clear startup guides
└── LICENSE                  # Open-source license (e.g., MIT)

from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel, EmailStr
from typing import List, Optional
from datetime import datetime

app = FastAPI(title="CareStream Hospital Management API", version="1.0.0")

# Data Models (Representing our UML Entities)
class PatientBase(BaseModel):
    name: str
    email: EmailStr
    phone: str
    date_of_birth: str

class PatientCreate(PatientBase):
    pass

class Patient(PatientBase):
    id: int
    registration_date: datetime

    class Config:
        orm_mode = True

# Mock Database Store
database_patients = []
patient_id_counter = 1

@app.post("/api/patients", response_model=Patient, status_code=201)
def register_patient(patient: PatientCreate):
    global patient_id_counter
    new_patient = Patient(
        id=patient_id_counter,
        name=patient.name,
        email=patient.email,
        phone=patient.phone,
        date_of_birth=patient.date_of_birth,
        registration_date=datetime.now()
    )
    database_patients.append(new_patient)
    patient_id_counter += 1
    return new_patient

@app.get("/api/patients", response_model=List[Patient])
def get_all_patients():
    return database_patients
import React, { useState, useEffect } from 'react';

interface Patient {
  id: number;
  name: string;
  email: string;
  phone: string;
  date_of_birth: string;
  registration_date: string;
}

export default function App() {
  const [patients, setPatients] = useState<Patient[]>([]);
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [phone, setPhone] = useState('');
  const [dob, setDob] = useState('');

  // Fetch registered patients instantly on load
  useEffect(() => {
    fetch('/api/patients')
      .then(res => res.json())
      .then(data => setPatients(data))
      .catch(err => console.error("Error fetching data:", err));
  }, []);

  const handleRegister = async (e: React.FormEvent) => {
    e.preventDefault();
    const response = await fetch('/api/patients', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name, email, phone, date_of_birth: dob }),
    });

    if (response.ok) {
      const newPatient = await response.json();
      setPatients([...patients, newPatient]);
      setName(''); setEmail(''); setPhone(''); setDob('');
    }
  };

  return (
    <div style={{ padding: '24px', fontFamily: 'system-ui, sans-serif', maxWidth: '800px', margin: '0 auto' }}>
      <h1 style={{ color: '#0284c7' }}>🏥 CareStream Hospital Portal</h1>
      
      {/* Patient Registration Form Component */}
      <form onSubmit={handleRegister} style={{ display: 'flex', flexDirection: 'column', gap: '12px', background: '#f0f9ff', padding: '20px', borderRadius: '8px' }}>
        <h3>In-Processing: Register New Patient</h3>
        <input type="text" placeholder="Full Name" value={name} onChange={e => setName(e.target.value)} required style={{ padding: '8px' }} />
        <input type="email" placeholder="Email Address" value={email} onChange={e => setEmail(e.target.value)} required style={{ padding: '8px' }} />
        <input type="tel" placeholder="Phone Number" value={phone} onChange={e => setPhone(e.target.value)} required style={{ padding: '8px' }} />
        <input type="date" value={dob} onChange={e => setDob(e.target.value)} required style={{ padding: '8px' }} />
        <button type="submit" style={{ background: '#0284c7', color: 'white', border: 'none', padding: '10px', borderRadius: '4px', cursor: 'pointer' }}>Register Patient</button>
      </form>

      {/* Dynamic Data Table view */}
      <h3 style={{ marginTop: '32px' }}>Current Admitted Patient Roster</h3>
      <table style={{ width: '100%', borderCollapse: 'collapse', marginTop: '8px' }}>
        <thead>
          <tr style={{ background: '#e2e8f0', textAlign: 'left' }}>
            <th style={{ padding: '8px' }}>ID</th>
            <th style={{ padding: '8px' }}>Name</th>
            <th style={{ padding: '8px' }}>Contact</th>
            <th style={{ padding: '8px' }}>DOB</th>
          </tr>
        </thead>
        <tbody>
          {patients.map(p => (
            <tr key={p.id} style={{ borderBottom: '1px solid #cbd5e1' }}>
              <td style={{ padding: '8px' }}>{p.id}</td>
              <td style={{ padding: '8px', fontWeight: 'bold' }}>{p.name}</td>
              <td style={{ padding: '8px' }}>{p.email} | {p.phone}</td>
              <td style={{ padding: '8px' }}>{p.date_of_birth}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
# Initialize local git tracking
git init

# Track all code files 
git add .

# Save snapshot locally
git commit -m "feat: initial commit of system architecture, FastAPI backend, and React frontend"

# Link your local machine to your online GitHub cloud repository
git remote add origin https://github.com

# Safely push the code up to your master branch
git branch -M main
git push -u origin main
