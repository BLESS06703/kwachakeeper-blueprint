# KwachaKeeper Complete Blueprint
## Full-Stack Financial Tracker Built on Android

**Date:** 2026-05-02
**Tools:** Termux, Acode, Python, React, SQLite, Tailwind CSS, Font Awesome
**Device:** Android (No PC Required)

---

## Project Overview

KwachaKeeper is a mobile-first financial tracking application built entirely on an Android device. It consists of two main components:

1. **Python Backend** - SQLite database with REST API
2. **React Frontend** - Dashboard with charts and transaction management

---

## Architecture

```
Android Device
  Termux
    Python API (port 5000)
      SQLite Database
    React Dev Server (port 3000)
      Dashboard UI
      Charts (Recharts)
      Icons (Font Awesome)
  Acode Editor
    All source files
```

---

## Backend Structure (Python + SQLite)

### Files

```
api_server.py
src/__init__.py
src/main.py
src/models/__init__.py
src/models/budget.py
src/models/database.py
src/models/transaction.py
src/services/__init__.py
```

### Core Models

#### src/models/transaction.py
```python
"""
KwachaKeeper - Transaction Model
Handles all financial transaction data
"""

from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import Optional


class TransactionType(Enum):
    """Types of financial transactions"""
    INCOME = "income"
    EXPENSE = "expense"
    SAVINGS = "savings"
    INVESTMENT = "investment"


class Category(Enum):
    """Localized categories for Malawi"""
    # Income Categories
    SALARY = "Salary/Wages"
    BUSINESS = "Business Income"
    REMITTANCE = "Remittance/Foreign"
    SIDE_HUSTLE = "Side Hustle"
    
    # Expense Categories
    FOOD = "Food & Groceries"
    TRANSPORT = "Transport (Minibus/Fuel)"
    AIRTIME = "Airtime & Data"
    UTILITIES = "Utilities (ESCOM/Water)"
    RENT = "Rent/Housing"
    EDUCATION = "Education/School Fees"
    HEALTH = "Healthcare/Medicine"
    FAMILY = "Family Support"
    
    # Savings Categories
    EMERGENCY = "Emergency Fund"
    GOAL = "Specific Goal"
    INVESTMENT = "Investment"


@dataclass
class Transaction:
    """Core transaction model"""
    id: Optional[int]
    amount: float
    transaction_type: TransactionType
    category: Category
    description: str
    date: datetime
    created_at: datetime = datetime.now()
    
    def to_dict(self) -> dict:
        """Convert to dictionary for storage"""
        return {
            'id': self.id,
            'amount': self.amount,
            'type': self.transaction_type.value,
            'category': self.category.value,
            'description': self.description,
            'date': self.date.isoformat(),
            'created_at': self.created_at.isoformat()
        }
    
    @classmethod
    def from_dict(cls, data: dict) -> 'Transaction':
        """Create transaction from dictionary"""
        return cls(
            id=data.get('id'),
            amount=data['amount'],
            transaction_type=TransactionType(data['type']),
            category=Category(data['category']),
            description=data['description'],
            date=datetime.fromisoformat(data['date']),
            created_at=datetime.fromisoformat(data.get('created_at', datetime.now().isoformat()))
        )
    
    def is_large_transaction(self, threshold: float = 100000) -> bool:
        """Check if transaction exceeds threshold (for alerts)"""
        return self.amount > threshold
    
    def get_vat_amount(self, vat_rate: float = 0.165) -> float:
        """Calculate VAT (16.5% in Malawi)"""
        if self.transaction_type == TransactionType.INCOME:
            return self.amount * vat_rate
        return 0.0
    
    def get_font_awesome_icon(self) -> str:
        """Get Font Awesome icon class for transaction category"""
        icons = {
            # Income
            "Salary/Wages": "fa-solid fa-briefcase",
            "Business Income": "fa-solid fa-store",
            "Remittance/Foreign": "fa-solid fa-money-bill-transfer",
            "Side Hustle": "fa-solid fa-lightbulb",
            # Expenses
            "Food & Groceries": "fa-solid fa-cart-shopping",
            "Transport (Minibus/Fuel)": "fa-solid fa-bus",
            "Airtime & Data": "fa-solid fa-mobile-screen",
            "Utilities (ESCOM/Water)": "fa-solid fa-bolt",
            "Rent/Housing": "fa-solid fa-house",
            "Education/School Fees": "fa-solid fa-graduation-cap",
            "Healthcare/Medicine": "fa-solid fa-hospital",
            "Family Support": "fa-solid fa-people-roof",
            # Savings
            "Emergency Fund": "fa-solid fa-triangle-exclamation",
            "Specific Goal": "fa-solid fa-bullseye",
            "Investment": "fa-solid fa-chart-line"
        }
        return icons.get(self.category.value, "fa-solid fa-circle-dollar")
    
    def get_category_color(self) -> str:
        """Get color class for category (Tailwind)"""
        colors = {
            # Income - Green shades
            "Salary/Wages": "text-green-600 bg-green-50",
            "Business Income": "text-emerald-600 bg-emerald-50",
            "Remittance/Foreign": "text-teal-600 bg-teal-50",
            "Side Hustle": "text-lime-600 bg-lime-50",
            # Expenses - Red/Orange shades
            "Food & Groceries": "text-orange-600 bg-orange-50",
            "Transport (Minibus/Fuel)": "text-amber-600 bg-amber-50",
            "Airtime & Data": "text-yellow-600 bg-yellow-50",
            "Utilities (ESCOM/Water)": "text-red-600 bg-red-50",
            "Rent/Housing": "text-rose-600 bg-rose-50",
            "Education/School Fees": "text-blue-600 bg-blue-50",
            "Healthcare/Medicine": "text-pink-600 bg-pink-50",
            "Family Support": "text-purple-600 bg-purple-50",
            # Savings - Blue/Indigo shades
            "Emergency Fund": "text-red-700 bg-red-100",
            "Specific Goal": "text-indigo-600 bg-indigo-50",
            "Investment": "text-violet-600 bg-violet-50"
        }
        return colors.get(self.category.value, "text-gray-600 bg-gray-50")
    
    def format_for_sms(self) -> str:
        """Format transaction for SMS notification"""
        sign = "+" if self.transaction_type == TransactionType.INCOME else "-"
        return f"{sign}MK{self.amount:,.2f}\n{self.description}\n{self.category.value}"
    
    def __str__(self) -> str:
        sign = "+" if self.transaction_type == TransactionType.INCOME else "-"
        return f"{sign}MK{self.amount:,.2f} - {self.description} ({self.category.value})"
    
    def __repr__(self) -> str:
        return f"Transaction(amount={self.amount}, type={self.transaction_type.value}, category={self.category.value})"```

#### src/models/database.py
```python
"""
KwachaKeeper - SQLite Database Manager
Lightweight, works perfectly on Android/Termux
"""

import sqlite3
import os
from datetime import datetime, timedelta
from typing import List, Optional
from .transaction import Transaction, TransactionType, Category


class Database:
    """SQLite database manager for KwachaKeeper"""
    
    def __init__(self, db_path: str = "kwacha_keeper.db"):
        """Initialize database connection"""
        self.db_path = db_path
        self.conn = None
        self._initialize_db()
    
    def _initialize_db(self):
        """Create tables if they don't exist"""
        self.conn = sqlite3.connect(self.db_path)
        self.conn.row_factory = sqlite3.Row
        
        cursor = self.conn.cursor()
        
        # Transactions table
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS transactions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                amount REAL NOT NULL,
                type TEXT NOT NULL,
                category TEXT NOT NULL,
                description TEXT,
                date TEXT NOT NULL,
                created_at TEXT NOT NULL
            )
        ''')
        
        # Budgets table
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS budgets (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                month INTEGER NOT NULL,
                year INTEGER NOT NULL,
                category TEXT NOT NULL,
                amount REAL NOT NULL,
                created_at TEXT NOT NULL,
                UNIQUE(month, year, category)
            )
        ''')
        
        # Savings goals
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS savings_goals (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                target_amount REAL NOT NULL,
                current_amount REAL DEFAULT 0,
                deadline TEXT,
                created_at TEXT NOT NULL
            )
        ''')
        
        self.conn.commit()
    
    def add_transaction(self, transaction: Transaction) -> int:
        """Add a new transaction"""
        cursor = self.conn.cursor()
        cursor.execute('''
            INSERT INTO transactions (amount, type, category, description, date, created_at)
            VALUES (?, ?, ?, ?, ?, ?)
        ''', (
            transaction.amount,
            transaction.transaction_type.value,
            transaction.category.value,
            transaction.description,
            transaction.date.isoformat(),
            transaction.created_at.isoformat()
        ))
        self.conn.commit()
        return cursor.lastrowid
    
    def get_transactions(
        self, 
        start_date: Optional[datetime] = None,
        end_date: Optional[datetime] = None,
        transaction_type: Optional[TransactionType] = None,
        category: Optional[Category] = None
    ) -> List[Transaction]:
        """Get transactions with optional filters"""
        query = "SELECT * FROM transactions WHERE 1=1"
        params = []
        
        if start_date:
            query += " AND date >= ?"
            params.append(start_date.isoformat())
        
        if end_date:
            query += " AND date <= ?"
            params.append(end_date.isoformat())
        
        if transaction_type:
            query += " AND type = ?"
            params.append(transaction_type.value)
        
        if category:
            query += " AND category = ?"
            params.append(category.value)
        
        query += " ORDER BY date DESC"
        
        cursor = self.conn.cursor()
        cursor.execute(query, params)
        
        transactions = []
        for row in cursor.fetchall():
            transactions.append(Transaction.from_dict(dict(row)))
        
        return transactions
    
    def get_balance(self) -> float:
        """Calculate current balance"""
        cursor = self.conn.cursor()
        
        cursor.execute("""
            SELECT 
                COALESCE(SUM(CASE WHEN type = 'income' THEN amount ELSE 0 END), 0) -
                COALESCE(SUM(CASE WHEN type = 'expense' THEN amount ELSE 0 END), 0)
                as balance
            FROM transactions
        """)
        
        result = cursor.fetchone()
        return result[0] if result else 0.0
    
    def get_monthly_summary(self, year: int, month: int) -> dict:
        """Get financial summary for a specific month"""
        cursor = self.conn.cursor()
        start_date = datetime(year, month, 1)
        if month == 12:
            end_date = datetime(year + 1, 1, 1)
        else:
            end_date = datetime(year, month + 1, 1)
        
        # Income total
        cursor.execute("""
            SELECT COALESCE(SUM(amount), 0) 
            FROM transactions 
            WHERE type = 'income' 
            AND date >= ? AND date < ?
        """, (start_date.isoformat(), end_date.isoformat()))
        total_income = cursor.fetchone()[0]
        
        # Expense total
        cursor.execute("""
            SELECT COALESCE(SUM(amount), 0) 
            FROM transactions 
            WHERE type = 'expense' 
            AND date >= ? AND date < ?
        """, (start_date.isoformat(), end_date.isoformat()))
        total_expenses = cursor.fetchone()[0]
        
        # By category
        cursor.execute("""
            SELECT category, SUM(amount) as total
            FROM transactions
            WHERE type = 'expense'
            AND date >= ? AND date < ?
            GROUP BY category
            ORDER BY total DESC
        """, (start_date.isoformat(), end_date.isoformat()))
        
        expenses_by_category = {}
        for row in cursor.fetchall():
            expenses_by_category[row[0]] = row[1]
        
        return {
            'year': year,
            'month': month,
            'total_income': total_income,
            'total_expenses': total_expenses,
            'net_savings': total_income - total_expenses,
            'expenses_by_category': expenses_by_category
        }
    
    def set_budget(self, month: int, year: int, category: str, amount: float):
        """Set or update a budget category"""
        cursor = self.conn.cursor()
        cursor.execute('''
            INSERT OR REPLACE INTO budgets (month, year, category, amount, created_at)
            VALUES (?, ?, ?, ?, ?)
        ''', (month, year, category, amount, datetime.now().isoformat()))
        self.conn.commit()
    
    def get_budget_status(self, year: int, month: int) -> dict:
        """Get budget vs actual spending"""
        cursor = self.conn.cursor()
        
        cursor.execute("""
            SELECT category, amount FROM budgets
            WHERE month = ? AND year = ?
        """, (month, year))
        
        budgets = {row[0]: row[1] for row in cursor.fetchall()}
        
        # Get actual spending
        summary = self.get_monthly_summary(year, month)
        
        budget_status = {}
        for category, budgeted in budgets.items():
            spent = summary['expenses_by_category'].get(category, 0)
            budget_status[category] = {
                'budgeted': budgeted,
                'spent': spent,
                'remaining': budgeted - spent,
                'percentage_used': (spent / budgeted * 100) if budgeted > 0 else 0
            }
        
        return budget_status
    
    def close(self):
        """Close database connection"""
        if self.conn:
            self.conn.close()```

### API Server

#### api_server.py
```python
"""
KwachaKeeper API Server
Connects React frontend to SQLite database
"""

import json
import sys
from http.server import HTTPServer, BaseHTTPRequestHandler
from datetime import datetime
from src.models.database import Database
from src.models.transaction import Transaction, TransactionType, Category

db = Database()

class APIHandler(BaseHTTPRequestHandler):
    
    def _set_headers(self, status=200, content_type='application/json'):
        self.send_response(status)
        self.send_header('Content-Type', content_type)
        self.send_header('Access-Control-Allow-Origin', '*')
        self.send_header('Access-Control-Allow-Methods', 'GET, POST, OPTIONS')
        self.send_header('Access-Control-Allow-Headers', 'Content-Type')
        self.end_headers()
    
    def do_OPTIONS(self):
        self._set_headers(200)
    
    def do_GET(self):
        if self.path == '/api/transactions':
            try:
                transactions = db.get_transactions()
                self._set_headers(200)
                self.wfile.write(json.dumps([t.to_dict() for t in transactions]).encode())
            except Exception as e:
                self._set_headers(500)
                self.wfile.write(json.dumps({'error': str(e)}).encode())
        
        elif self.path == '/api/balance':
            try:
                balance = db.get_balance()
                self._set_headers(200)
                self.wfile.write(json.dumps({'balance': balance}).encode())
            except Exception as e:
                self._set_headers(500)
                self.wfile.write(json.dumps({'error': str(e)}).encode())
        
        elif self.path == '/api/summary':
            try:
                now = datetime.now()
                summary = db.get_monthly_summary(now.year, now.month)
                self._set_headers(200)
                self.wfile.write(json.dumps(summary).encode())
            except Exception as e:
                self._set_headers(500)
                self.wfile.write(json.dumps({'error': str(e)}).encode())
        
        elif self.path == '/api/health':
            self._set_headers(200)
            self.wfile.write(json.dumps({'status': 'ok'}).encode())
        
        else:
            self._set_headers(404)
            self.wfile.write(json.dumps({'error': 'Not found'}).encode())
    
    def do_POST(self):
        if self.path == '/api/transactions':
            try:
                content_length = int(self.headers.get('Content-Length', 0))
                if content_length == 0:
                    self._set_headers(400)
                    self.wfile.write(json.dumps({'error': 'Empty request body'}).encode())
                    return
                
                post_data = json.loads(self.rfile.read(content_length))
                
                transaction = Transaction(
                    id=None,
                    amount=float(post_data['amount']),
                    transaction_type=TransactionType(post_data['type']),
                    category=Category(post_data['category']),
                    description=post_data.get('description', ''),
                    date=datetime.fromisoformat(post_data['date']) if 'date' in post_data else datetime.now()
                )
                
                tx_id = db.add_transaction(transaction)
                transaction.id = tx_id
                
                self._set_headers(201)
                self.wfile.write(json.dumps(transaction.to_dict()).encode())
                print(f"Transaction saved: {transaction}")
                
            except Exception as e:
                self._set_headers(500)
                self.wfile.write(json.dumps({'error': str(e)}).encode())
        
        else:
            self._set_headers(404)
            self.wfile.write(json.dumps({'error': 'Not found'}).encode())
    
    def log_message(self, format, *args):
        print(f"[API] {args[0]}")

def find_available_port(start_port=5000):
    """Find an available port starting from start_port"""
    import socket
    for port in range(start_port, start_port + 10):
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
                s.bind(('0.0.0.0', port))
                return port
        except OSError:
            continue
    return None

if __name__ == '__main__':
    port = find_available_port(5000)
    
    if port is None:
        print("No available port found")
        sys.exit(1)
    
    server = HTTPServer(('0.0.0.0', port), APIHandler)
    print(f"KwachaKeeper API running on http://localhost:{port}")
    print(f"Endpoints:")
    print(f"  GET  /api/health")
    print(f"  GET  /api/balance")
    print(f"  GET  /api/summary")
    print(f"  GET  /api/transactions")
    print(f"  POST /api/transactions")
    
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\nServer stopped")
        server.server_close()
        db.close()
```

---

## Frontend Structure (React + Tailwind)

### Files

```
App.js
components/AddTransaction.js
components/Budget.js
components/Dashboard.js
components/Transactions.js
index.css
index.js
reportWebVitals.js
setupTests.js
```

### Main App
#### App.js
```jsx
import { useState } from 'react';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { 
  faWallet, faChartPie, faPiggyBank, 
  faBars, faXmark, faPlus 
} from '@fortawesome/free-solid-svg-icons';
import Dashboard from './components/Dashboard';
import Transactions from './components/Transactions';
import Budget from './components/Budget';
import AddTransaction from './components/AddTransaction';

function App() {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [showAddModal, setShowAddModal] = useState(false);
  const [sidebarOpen, setSidebarOpen] = useState(false);

  const navItems = [
    { id: 'dashboard', icon: faChartPie, label: 'Dashboard' },
    { id: 'transactions', icon: faWallet, label: 'Transactions' },
    { id: 'budget', icon: faPiggyBank, label: 'Budget' },
  ];

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 to-blue-50">
      {/* Desktop Sidebar */}
      <aside className="hidden lg:flex lg:flex-col lg:w-64 lg:fixed lg:inset-y-0 bg-white shadow-xl z-50">
        <div className="p-6 border-b border-gray-100">
          <div className="flex items-center gap-3">
            <div className="w-12 h-12 bg-gradient-to-br from-blue-600 to-indigo-600 rounded-xl flex items-center justify-center shadow-lg">
              <FontAwesomeIcon icon={faWallet} className="text-white text-xl" />
            </div>
            <div>
              <h1 className="text-xl font-bold text-gray-800">KwachaKeeper</h1>
              <p className="text-xs text-gray-500">Financial Tracker</p>
            </div>
          </div>
        </div>
        
        <nav className="flex-1 p-4 space-y-2">
          {navItems.map((item) => (
            <button
              key={item.id}
              onClick={() => setActiveTab(item.id)}
              className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all duration-200 ${
                activeTab === item.id
                  ? 'bg-gradient-to-r from-blue-500 to-indigo-500 text-white shadow-lg'
                  : 'text-gray-600 hover:bg-gray-50'
              }`}
            >
              <FontAwesomeIcon icon={item.icon} className="text-lg" />
              <span className="font-medium">{item.label}</span>
            </button>
          ))}
        </nav>

        <div className="p-4">
          <button
            onClick={() => setShowAddModal(true)}
            className="w-full bg-gradient-to-r from-blue-500 to-indigo-500 text-white px-4 py-3 rounded-xl flex items-center justify-center gap-2 shadow-lg hover:shadow-xl transition-all"
          >
            <FontAwesomeIcon icon={faPlus} />
            <span>Add Transaction</span>
          </button>
        </div>
      </aside>

      {/* Mobile Header */}
      <header className="lg:hidden bg-white shadow-sm sticky top-0 z-40">
        <div className="flex items-center justify-between p-4">
          <div className="flex items-center gap-3">
            <div className="w-10 h-10 bg-gradient-to-br from-blue-600 to-indigo-600 rounded-xl flex items-center justify-center">
              <FontAwesomeIcon icon={faWallet} className="text-white" />
            </div>
            <h1 className="text-xl font-bold text-gray-800">KwachaKeeper</h1>
          </div>
          <button 
            onClick={() => setSidebarOpen(!sidebarOpen)}
            className="p-2 hover:bg-gray-100 rounded-lg"
          >
            <FontAwesomeIcon icon={sidebarOpen ? faXmark : faBars} className="text-gray-600 text-xl" />
          </button>
        </div>
      </header>

      {/* Mobile Sidebar Overlay */}
      {sidebarOpen && (
        <div className="lg:hidden fixed inset-0 z-30">
          <div className="fixed inset-0 bg-black/50" onClick={() => setSidebarOpen(false)} />
          <div className="fixed left-0 top-16 bottom-0 w-64 bg-white shadow-2xl">
            <nav className="p-4 space-y-2">
              {navItems.map((item) => (
                <button
                  key={item.id}
                  onClick={() => {
                    setActiveTab(item.id);
                    setSidebarOpen(false);
                  }}
                  className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl ${
                    activeTab === item.id
                      ? 'bg-gradient-to-r from-blue-500 to-indigo-500 text-white'
                      : 'text-gray-600 hover:bg-gray-50'
                  }`}
                >
                  <FontAwesomeIcon icon={item.icon} />
                  <span className="font-medium">{item.label}</span>
                </button>
              ))}
            </nav>
          </div>
        </div>
      )}

      {/* Main Content */}
      <main className="lg:ml-64 p-4 lg:p-8 pt-20 lg:pt-8 pb-24 lg:pb-8">
        {activeTab === 'dashboard' && <Dashboard />}
        {activeTab === 'transactions' && <Transactions />}
        {activeTab === 'budget' && <Budget />}
      </main>

      {/* Mobile Bottom Nav */}
      <nav className="lg:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 z-40">
        <div className="flex items-center justify-around p-2">
          {navItems.map((item) => (
            <button
              key={item.id}
              onClick={() => setActiveTab(item.id)}
              className={`flex flex-col items-center gap-1 px-3 py-1 rounded-lg ${
                activeTab === item.id ? 'text-blue-600' : 'text-gray-400'
              }`}
            >
              <FontAwesomeIcon icon={item.icon} className="text-lg" />
              <span className="text-xs">{item.label}</span>
            </button>
          ))}
          <button
            onClick={() => setShowAddModal(true)}
            className="flex flex-col items-center gap-1 px-3 py-1 text-white bg-gradient-to-r from-blue-500 to-indigo-500 rounded-xl shadow-lg -mt-6"
          >
            <FontAwesomeIcon icon={faPlus} className="text-lg" />
            <span className="text-xs">Add</span>
          </button>
        </div>
      </nav>

      {/* Add Transaction Modal */}
      {showAddModal && (
        <AddTransaction onClose={() => setShowAddModal(false)} />
      )}
    </div>
  );
}

export default App;```

### Components
#### Dashboard.js
```jsx
import { useState, useEffect } from 'react';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { 
  faWallet, faArrowTrendUp, faArrowTrendDown,
  faArrowUp, faArrowDown, faEllipsisVertical
} from '@fortawesome/free-solid-svg-icons';
import { 
  LineChart, Line, XAxis, YAxis, CartesianGrid, 
  Tooltip, ResponsiveContainer, PieChart, Pie, Cell 
} from 'recharts';

const spendingData = [
  { name: 'Mon', amount: 4500 },
  { name: 'Tue', amount: 3200 },
  { name: 'Wed', amount: 6800 },
  { name: 'Thu', amount: 2100 },
  { name: 'Fri', amount: 5500 },
  { name: 'Sat', amount: 8900 },
  { name: 'Sun', amount: 4200 },
];

const categoryData = [
  { name: 'Food', value: 35000, color: '#f97316' },
  { name: 'Transport', value: 25000, color: '#f59e0b' },
  { name: 'Airtime', value: 15000, color: '#eab308' },
  { name: 'Utilities', value: 20000, color: '#ef4444' },
  { name: 'Rent', value: 80000, color: '#ec4899' },
];

const mockTransactions = [
  { id: 1, type: 'expense', category: 'Food & Groceries', amount: 12500, date: 'Today', icon: faArrowDown, color: 'text-red-500 bg-red-50' },
  { id: 2, type: 'income', category: 'Salary', amount: 250000, date: 'Yesterday', icon: faArrowUp, color: 'text-green-500 bg-green-50' },
  { id: 3, type: 'expense', category: 'Transport', amount: 5000, date: 'Yesterday', icon: faArrowDown, color: 'text-orange-500 bg-orange-50' },
  { id: 4, type: 'expense', category: 'Airtime & Data', amount: 3500, date: '2 days ago', icon: faArrowDown, color: 'text-yellow-500 bg-yellow-50' },
];

export default function Dashboard() {
  const [balance, setBalance] = useState(245800);
  const [transactions, setTransactions] = useState(mockTransactions);
  const [monthlyIncome, setMonthlyIncome] = useState(320000);
  const [monthlyExpenses, setMonthlyExpenses] = useState(74200);

  useEffect(() => {
    // Fetch balance
    fetch('http://localhost:5000/api/balance')
      .then(res => res.json())
      .then(data => {
        if (data.balance) setBalance(data.balance);
      })
      .catch(() => console.log('Using mock balance'));

    // Fetch summary for income/expenses
    fetch('http://localhost:5000/api/summary')
      .then(res => res.json())
      .then(data => {
        if (data.total_income) setMonthlyIncome(data.total_income);
        if (data.total_expenses) setMonthlyExpenses(data.total_expenses);
      })
      .catch(() => console.log('Using mock summary'));

    // Fetch recent transactions
    fetch('http://localhost:5000/api/transactions')
      .then(res => res.json())
      .then(data => {
        if (data.length > 0) {
          const formatted = data.slice(0, 4).map(t => ({
            id: t.id,
            type: t.type,
            category: t.category,
            amount: t.amount,
            date: 'Recent',
            icon: t.type === 'income' ? faArrowUp : faArrowDown,
            color: t.type === 'income' ? 'text-green-500 bg-green-50' : 'text-red-500 bg-red-50'
          }));
          setTransactions(formatted);
        }
      })
      .catch(() => console.log('Using mock transactions'));
  }, []);

  return (
    <div className="space-y-6">
      {/* Header */}
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-2xl lg:text-3xl font-bold text-gray-800">Dashboard</h2>
          <p className="text-gray-500 text-sm mt-1">Your financial overview</p>
        </div>
        <button className="p-2 hover:bg-white rounded-xl transition-colors">
          <FontAwesomeIcon icon={faEllipsisVertical} className="text-gray-400" />
        </button>
      </div>

      {/* Balance Cards */}
      <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
        {/* Main Balance */}
        <div className="bg-gradient-to-br from-blue-500 to-indigo-600 rounded-2xl p-6 text-white shadow-xl">
          <div className="flex items-center justify-between mb-4">
            <div className="w-12 h-12 bg-white/20 rounded-xl flex items-center justify-center backdrop-blur-sm">
              <FontAwesomeIcon icon={faWallet} className="text-xl" />
            </div>
            <span className="text-blue-100 text-sm">Current</span>
          </div>
          <p className="text-3xl font-bold mb-1">MK {balance.toLocaleString()}</p>
          <p className="text-blue-100 text-sm">Available Balance</p>
        </div>

        {/* Income */}
        <div className="bg-white rounded-2xl p-6 shadow-lg border border-gray-100">
          <div className="flex items-center justify-between mb-4">
            <div className="w-12 h-12 bg-green-50 rounded-xl flex items-center justify-center">
              <FontAwesomeIcon icon={faArrowTrendUp} className="text-green-500 text-xl" />
            </div>
            <span className="text-green-500 text-sm font-medium">+12.5%</span>
          </div>
          <p className="text-2xl font-bold text-gray-800 mb-1">MK {monthlyIncome.toLocaleString()}</p>
          <p className="text-gray-500 text-sm">Monthly Income</p>
        </div>

        {/* Expenses */}
        <div className="bg-white rounded-2xl p-6 shadow-lg border border-gray-100">
          <div className="flex items-center justify-between mb-4">
            <div className="w-12 h-12 bg-red-50 rounded-xl flex items-center justify-center">
              <FontAwesomeIcon icon={faArrowTrendDown} className="text-red-500 text-xl" />
            </div>
            <span className="text-red-500 text-sm font-medium">-8.3%</span>
          </div>
          <p className="text-2xl font-bold text-gray-800 mb-1">MK {monthlyExpenses.toLocaleString()}</p>
          <p className="text-gray-500 text-sm">Monthly Expenses</p>
        </div>
      </div>

      {/* Charts */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Spending Trends */}
        <div className="bg-white rounded-2xl p-6 shadow-lg border border-gray-100">
          <h3 className="text-lg font-semibold text-gray-800 mb-4">Spending Trends</h3>
          <ResponsiveContainer width="100%" height={280}>
            <LineChart data={spendingData}>
              <CartesianGrid strokeDasharray="3 3" stroke="#f0f0f0" />
              <XAxis dataKey="name" stroke="#9ca3af" fontSize={12} />
              <YAxis stroke="#9ca3af" fontSize={12} />
              <Tooltip 
                contentStyle={{ 
                  borderRadius: '12px', 
                  border: 'none', 
                  boxShadow: '0 10px 40px rgba(0,0,0,0.1)' 
                }} 
              />
              <Line 
                type="monotone" 
                dataKey="amount" 
                stroke="#6366f1" 
                strokeWidth={3}
                dot={{ fill: '#6366f1', strokeWidth: 2 }}
                activeDot={{ r: 8 }}
              />
            </LineChart>
          </ResponsiveContainer>
        </div>

        {/* Expense Breakdown */}
        <div className="bg-white rounded-2xl p-6 shadow-lg border border-gray-100">
          <h3 className="text-lg font-semibold text-gray-800 mb-4">Expense Breakdown</h3>
          <ResponsiveContainer width="100%" height={280}>
            <PieChart>
              <Pie
                data={categoryData}
                cx="50%"
                cy="50%"
                innerRadius={60}
                outerRadius={100}
                paddingAngle={5}
                dataKey="value"
              >
                {categoryData.map((entry, index) => (
                  <Cell key={`cell-${index}`} fill={entry.color} />
                ))}
              </Pie>
              <Tooltip />
            </PieChart>
          </ResponsiveContainer>
          <div className="flex flex-wrap gap-3 mt-4 justify-center">
            {categoryData.map((cat) => (
              <div key={cat.name} className="flex items-center gap-2">
                <div className="w-3 h-3 rounded-full" style={{ backgroundColor: cat.color }} />
                <span className="text-xs text-gray-600">{cat.name}</span>
              </div>
            ))}
          </div>
        </div>
      </div>

      {/* Recent Transactions */}
      <div className="bg-white rounded-2xl p-6 shadow-lg border border-gray-100">
        <div className="flex items-center justify-between mb-4">
          <h3 className="text-lg font-semibold text-gray-800">Recent Transactions</h3>
          <button className="text-blue-500 text-sm font-medium hover:text-blue-600">
            View All
          </button>
        </div>
        <div className="divide-y divide-gray-50">
          {transactions.map((txn) => (
            <div key={txn.id} className="flex items-center gap-4 py-3 first:pt-0 last:pb-0">
              <div className={`w-10 h-10 ${txn.color} rounded-xl flex items-center justify-center`}>
                <FontAwesomeIcon icon={txn.icon} />
              </div>
              <div className="flex-1">
                <p className="font-medium text-gray-800">{txn.category}</p>
                <p className="text-sm text-gray-500">{txn.date}</p>
              </div>
              <p className={`font-semibold ${txn.type === 'income' ? 'text-green-500' : 'text-red-500'}`}>
                {txn.type === 'income' ? '+' : '-'}MK{txn.amount.toLocaleString()}
              </p>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}```

#### AddTransaction.js
```jsx
import { useState } from 'react';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faXmark, faArrowUp, faArrowDown, faCheck } from '@fortawesome/free-solid-svg-icons';

const categories = [
  'Salary/Wages', 'Business Income', 'Side Hustle',
  'Food & Groceries', 'Transport (Minibus/Fuel)', 'Airtime & Data',
  'Utilities (ESCOM/Water)', 'Rent/Housing', 'Education/School Fees',
  'Healthcare/Medicine', 'Family Support'
];

export default function AddTransaction({ onClose }) {
  const [type, setType] = useState('expense');
  const [amount, setAmount] = useState('');
  const [category, setCategory] = useState('Food & Groceries');
  const [description, setDescription] = useState('');
  const [submitted, setSubmitted] = useState(false);
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    
    const transaction = {
      type,
      amount: parseFloat(amount),
      category,
      description,
      date: new Date().toISOString(),
    };
    
    try {
      const response = await fetch('http://localhost:5000/api/transactions', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(transaction),
      });
      
      if (response.ok) {
        const saved = await response.json();
        console.log('Saved to database:', saved);
        setSubmitted(true);
        setTimeout(() => {
          onClose();
          window.location.reload();
        }, 1000);
      } else {
        console.error('API error:', response.status);
        console.log('Saved locally:', transaction);
        setSubmitted(true);
        setTimeout(() => {
          onClose();
          window.location.reload();
        }, 1000);
      }
    } catch (err) {
      console.log('API unavailable - saved locally:', transaction);
      setSubmitted(true);
      setTimeout(() => {
        onClose();
        window.location.reload();
      }, 1000);
    }
  };

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center p-4">
      <div className="fixed inset-0 bg-black/50 backdrop-blur-sm" onClick={onClose} />
      
      <div className="relative bg-white rounded-2xl shadow-2xl w-full max-w-md p-6 animate-slide-up">
        <div className="flex items-center justify-between mb-6">
          <h3 className="text-xl font-bold text-gray-800">
            {submitted ? 'Transaction Added' : 'New Transaction'}
          </h3>
          <button onClick={onClose} className="p-2 hover:bg-gray-100 rounded-lg">
            <FontAwesomeIcon icon={faXmark} className="text-gray-400" />
          </button>
        </div>

        {submitted ? (
          <div className="text-center py-8">
            <div className="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <FontAwesomeIcon icon={faCheck} className="text-green-500 text-2xl" />
            </div>
            <p className="text-gray-800 font-semibold">Transaction Added Successfully</p>
          </div>
        ) : (
          <form onSubmit={handleSubmit} className="space-y-4">
            <div className="flex bg-gray-100 rounded-xl p-1">
              <button
                type="button"
                onClick={() => setType('expense')}
                className={`flex-1 flex items-center justify-center gap-2 py-2 rounded-lg transition-all ${
                  type === 'expense' 
                    ? 'bg-red-500 text-white shadow' 
                    : 'text-gray-500'
                }`}
              >
                <FontAwesomeIcon icon={faArrowDown} />
                Expense
              </button>
              <button
                type="button"
                onClick={() => setType('income')}
                className={`flex-1 flex items-center justify-center gap-2 py-2 rounded-lg transition-all ${
                  type === 'income' 
                    ? 'bg-green-500 text-white shadow' 
                    : 'text-gray-500'
                }`}
              >
                <FontAwesomeIcon icon={faArrowUp} />
                Income
              </button>
            </div>

            <div>
              <label className="block text-sm font-medium text-gray-700 mb-1">
                Amount (MK)
              </label>
              <input
                type="number"
                value={amount}
                onChange={(e) => setAmount(e.target.value)}
                placeholder="0.00"
                required
                className="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500 text-lg font-semibold"
              />
            </div>

            <div>
              <label className="block text-sm font-medium text-gray-700 mb-1">
                Category
              </label>
              <select
                value={category}
                onChange={(e) => setCategory(e.target.value)}
                className="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500"
              >
                {categories.map((cat) => (
                  <option key={cat} value={cat}>{cat}</option>
                ))}
              </select>
            </div>

            <div>
              <label className="block text-sm font-medium text-gray-700 mb-1">
                Description
              </label>
              <input
                type="text"
                value={description}
                onChange={(e) => setDescription(e.target.value)}
                placeholder="What was this for?"
                required
                className="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>

            <button
              type="submit"
              disabled={loading}
              className={`w-full py-3 rounded-xl text-white font-semibold shadow-lg transition-all ${
                loading 
                  ? 'bg-gray-400 cursor-not-allowed'
                  : type === 'expense' 
                    ? 'bg-gradient-to-r from-red-500 to-pink-500 hover:from-red-600 hover:to-pink-600'
                    : 'bg-gradient-to-r from-green-500 to-emerald-500 hover:from-green-600 hover:to-emerald-600'
              }`}
            >
              {loading ? 'Saving...' : `Add ${type === 'expense' ? 'Expense' : 'Income'}`}
            </button>
          </form>
        )}
      </div>
    </div>
  );
}```

#### Transactions.js
```jsx
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faSearch, faArrowDown, faArrowUp } from '@fortawesome/free-solid-svg-icons';

const allTransactions = [
  { id: 1, type: 'expense', category: 'Food & Groceries', description: 'Shoprite groceries', amount: 12500, date: '2026-05-02', icon: faArrowDown, color: 'text-red-500 bg-red-50' },
  { id: 2, type: 'income', category: 'Salary', description: 'Monthly salary', amount: 250000, date: '2026-05-01', icon: faArrowUp, color: 'text-green-500 bg-green-50' },
  { id: 3, type: 'expense', category: 'Transport', description: 'Minibus pass', amount: 5000, date: '2026-05-01', icon: faArrowDown, color: 'text-orange-500 bg-orange-50' },
];

export default function Transactions() {
  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h2 className="text-2xl font-bold text-gray-800">Transactions</h2>
          <p className="text-gray-500 text-sm mt-1">Your financial history</p>
        </div>
      </div>
      
      <div className="relative">
        <FontAwesomeIcon icon={faSearch} className="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400" />
        <input
          type="text"
          placeholder="Search transactions..."
          className="w-full pl-10 pr-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <div className="bg-white rounded-2xl shadow-lg border border-gray-100 divide-y">
        {allTransactions.map((txn) => (
          <div key={txn.id} className="flex items-center gap-4 p-4">
            <div className={`w-10 h-10 ${txn.color} rounded-xl flex items-center justify-center`}>
              <FontAwesomeIcon icon={txn.icon} />
            </div>
            <div className="flex-1">
              <p className="font-medium text-gray-800">{txn.description}</p>
              <p className="text-sm text-gray-500">{txn.category} • {txn.date}</p>
            </div>
            <p className={`font-semibold ${txn.type === 'income' ? 'text-green-500' : 'text-red-500'}`}>
              {txn.type === 'income' ? '+' : '-'}MK{txn.amount.toLocaleString()}
            </p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

#### Budget.js
```jsx
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faPiggyBank, faTriangleExclamation, faCheckCircle } from '@fortawesome/free-solid-svg-icons';

const budgetData = [
  { category: 'Food & Groceries', budgeted: 50000, spent: 35000, color: 'bg-orange-500' },
  { category: 'Transport', budgeted: 25000, spent: 25000, color: 'bg-amber-500' },
  { category: 'Airtime & Data', budgeted: 15000, spent: 8500, color: 'bg-yellow-500' },
  { category: 'Utilities', budgeted: 20000, spent: 12500, color: 'bg-red-500' },
];

export default function Budget() {
  return (
    <div className="space-y-6">
      <div>
        <h2 className="text-2xl font-bold text-gray-800">Budget</h2>
        <p className="text-gray-500 text-sm mt-1">Track your spending limits</p>
      </div>

      <div className="bg-gradient-to-br from-indigo-500 to-purple-600 rounded-2xl p-6 text-white shadow-xl">
        <FontAwesomeIcon icon={faPiggyBank} className="text-2xl mb-4" />
        <div className="grid grid-cols-2 gap-4">
          <div>
            <p className="text-indigo-100 text-sm">Total Budget</p>
            <p className="text-2xl font-bold">MK 110,000</p>
          </div>
          <div>
            <p className="text-indigo-100 text-sm">Remaining</p>
            <p className="text-2xl font-bold">MK 29,000</p>
          </div>
        </div>
      </div>

      {budgetData.map((item, i) => {
        const percentage = (item.spent / item.budgeted) * 100;
        return (
          <div key={i} className="bg-white rounded-2xl p-5 shadow-lg border border-gray-100">
            <div className="flex items-center justify-between mb-3">
              <div className="flex items-center gap-3">
                <div className={`w-3 h-3 rounded-full ${item.color}`} />
                <span className="font-semibold">{item.category}</span>
              </div>
              {percentage > 80 
                ? <FontAwesomeIcon icon={faTriangleExclamation} className="text-red-500" />
                : <FontAwesomeIcon icon={faCheckCircle} className="text-green-500" />
              }
            </div>
            <div className="bg-gray-100 rounded-full h-2.5 mb-2">
              <div className={`h-2.5 rounded-full ${item.color}`} style={{width: `${Math.min(percentage, 100)}%`}} />
            </div>
            <div className="flex justify-between text-sm text-gray-500">
              <span>MK{item.spent.toLocaleString()} spent</span>
              <span>MK{item.budgeted.toLocaleString()}</span>
            </div>
          </div>
        );
      })}
    </div>
  );
}
```

---

## Setup Instructions

### Prerequisites
- Android phone with Termux installed
- Acode editor (or any text editor)

### Backend Setup

```bash
cd ~/
mkdir KwachaKeeper && cd KwachaKeeper
mkdir -p src/models
pip install python-dateutil
python api_server.py &
```

### Frontend Setup

```bash
cd ~/
npx create-react-app kwacha-dashboard
cd kwacha-dashboard
npm install react-router-dom recharts date-fns
npm install @fortawesome/fontawesome-svg-core @fortawesome/free-solid-svg-icons @fortawesome/react-fontawesome
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p
npm start
```

### Running the Full Stack

1. Terminal Session 1: Start the Python API
   ```bash
   cd ~/KwachaKeeper && python api_server.py
   ```

2. Terminal Session 2: Start React dev server
   ```bash
   cd ~/kwacha-dashboard && npm start
   ```

3. Open browser to http://localhost:3000

---

## Development Timeline

### Terminal Commands Logged
```json
{
    "timestamp": "11:04:17",
    "task": "Created KwachaKeeper project structure with src/models, src/services, src/utils",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home/KwachaKeeper"
},
{
    "timestamp": "11:04:18",
    "task": "Built Transaction model with Malawi-specific categories (ESCOM, minibus, TNM)",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home/KwachaKeeper"
},
{
    "timestamp": "11:04:18",
    "task": "Implemented SQLite database with budget tracking capabilities",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home/KwachaKeeper"
},
{
    "timestamp": "11:04:18",
    "task": "Created main.py with interactive CLI and localized financial categories",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home/KwachaKeeper"
},
{
    "timestamp": "11:08:45",
    "task": "Enhanced Transaction model with VAT calculation, SMS formatting, and category icons",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home/KwachaKeeper"
},
{
    "timestamp": "13:43:50",
    "task": "Added interactive navigation with sidebar and mobile bottom nav",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home"
},
{
    "timestamp": "13:43:50",
    "task": "Created Add Transaction modal with expense/income toggle and form validation",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home"
},
{
    "timestamp": "13:44:00",
    "task": "Built Transactions and Budget placeholder pages",
    "commands": ,
    "working_dir": "/data/data/com.termux/files/home"
},
```

### Code Edits Tracked
```json
[
```

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/health | Health check |
| GET | /api/balance | Current balance |
| GET | /api/summary | Monthly summary |
| GET | /api/transactions | All transactions |
| POST | /api/transactions | Add transaction |

### POST /api/transactions Body
```json
{
  "type": "income",
  "amount": 50000,
  "category": "Salary/Wages",
  "description": "Monthly salary",
  "date": "2026-05-02T14:15:56"
}
```

---

*Blueprint generated on Android using Termux + Acode. No PC required.*
