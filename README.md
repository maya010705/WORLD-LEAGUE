const express = require('express');
const cors = require('cors');
const app = express();

app.use(cors());
app.use(express.json());

// Settings
app.get('/api/settings', (req, res) => {
    res.json({ settings: { brand: 'BOOYAH ARENA' } });
});

// Auth
app.post('/api/auth/login', (req, res) => {
    res.json({
        token: 'fake_jwt_token',
        user: { id: '1', name: 'Player', email: 'player@example.com', balance: 5000, role: 'player' }
    });
});

// Tournaments
app.get('/api/tournaments', (req, res) => {
    res.json({
        tournaments: [
            { id: '1', name: 'Squad Battle', entryFee: 500, prizePool: 50000, slots: 100, joined: 45, status: 'UPCOMING' }
        ]
    });
});

app.listen(3000, () => console.log('Server running on http://localhost:3000'));
