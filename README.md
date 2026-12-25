# tai-lieu-va-bai-tap-tlt12
/**
 * QuizEngine - Bộ máy làm bài & chấm điểm chung cho GitHub Pages
 * Dùng cho: bai-tap/*.html (Địa lí 12 và các môn/chuyên đề mở rộng)
 */
(function (global) {
    'use strict';

    const STORAGE_PREFIX = 'geo12_quiz_v1_';

    function normalizeText(val) {
        return String(val ?? '')
            .trim()
            .replace(',', '.')
            .toLowerCase();
    }

    function escapeHtml(str) {
        return String(str ?? '')
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;');
    }

    function isQuestionCorrect(question, userAnswer) {
        if (userAnswer === undefined || userAnswer === null || userAnswer === '') {
            return false;
        }

        if (question.type === 'number' || question.type === 'calc') {
            const parsed = Number(normalizeText(userAnswer));
            const expected = Number(normalizeText(question.answer));
            if (Number.isNaN(parsed) || Number.isNaN(expected)) return false;
            const tolerance = typeof question.tolerance === 'number' ? question.tolerance : 0.05;
            return Math.abs(parsed - expected) <= tolerance;
        }

        // Mặc định: trắc nghiệm (mcq) hoặc điền từ ngắn
        return normalizeText(userAnswer) === normalizeText(question.answer);
    }

    class QuizEngine {
        constructor(options) {
            if (!options || !options.container) {
                throw new Error('QuizEngine cần truyền "container" (CSS selector hoặc DOM element).');
            }

            this.container = typeof options.container === 'string'
                ? document.querySelector(options.container)
                : options.container;

            if (!this.container) {
                throw new Error('Không tìm thấy container cho QuizEngine.');
            }

            this.quizId = options.quizId || 'default_quiz';
            this.title = options.title || 'Bài luyện tập';
            this.questions = Array.isArray(options.questions) ? options.questions : [];
            this.userAnswers = {};
            this.checkedMap = {};
            this.submitted = false;

            this._loadSavedState();
            this.render();
        }

        _storageKey() {
            return STORAGE_PREFIX + this.quizId;
        }

        _loadSavedState() {
            try {
                const raw = global.localStorage.getItem(this._storageKey());
                if (!raw) return;
                const data = JSON.parse(raw);
                if (data && typeof data === 'object') {
                    this.userAnswers = data.userAnswers || {};
                    this.checkedMap = data.checkedMap || {};
                    this.submitted = Boolean(data.submitted);
                }
            } catch (_) {
                // Bỏ qua nếu trình duyệt chặn localStorage
            }
        }

        _saveState() {
            try {
                global.localStorage.setItem(this._storageKey(), JSON.stringify({
                    userAnswers: this.userAnswers,
                    checkedMap: this.checkedMap,
                    submitted: this.submitted,
                    updatedAt: new Date().toISOString()
                }));
            } catch (_) {
                // Bỏ qua nếu đầy bộ nhớ
            }
        }

        setAnswer(index, value) {
            this.userAnswers[index] = value;
            this._saveState();
        }

        checkQuestion(index) {
            this.checkedMap[index] = true;
            this._saveState();
            this.render();
        }

        grade() {
            let correctCount = 0;
            let answeredCount = 0;

            const details = this.questions.map((q, idx) => {
                const ans = this.userAnswers[idx];
                const hasAns = ans !== undefined && ans !== null && String(ans).trim() !== '';
                if (hasAns) answeredCount++;

                const isCorrect = isQuestionCorrect(q, ans);
                if (isCorrect) correctCount++;

                return {
                    index: idx,
                    userAnswer: ans ?? '',
                    correctAnswer: q.answer,
                    isCorrect
                };
            });

            const total = this.questions.length;
            const score10 = total > 0 ? Math.round((correctCount / total) * 1000) / 100 : 0;
            const percent = total > 0 ? Math.round((correctCount / total) * 100) : 0;

            return {
                quizId: this.quizId,
                title: this.title,
                correctCount,
                answeredCount,
                total,
                percent,
                score10,
                details
            };
        }

        submitAll() {
            this.submitted = true;
            this.questions.forEach((_, idx) => {
                this.checkedMap[idx] = true;
            });
            this._saveState();
            this.render();

            const summaryEl = this.container.querySelector('.qe-summary');
            if (summaryEl) {
                summaryEl.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
            }
            return this.grade();
        }

        reset() {
            this.userAnswers = {};
            this.checkedMap = {};
            this.submitted = false;
            try {
                global.localStorage.removeItem(this._storageKey());
            } catch (_) {}
            this.render();
        }

        render() {
            const result = this.grade();
            const showSummary = this.submitted || Object.keys(this.checkedMap).length === this.questions.length;

            const summaryHtml = `
                <div class="qe-summary ${this.submitted ? 'is-submitted' : ''}">
                    <div>
                        <strong>${escapeHtml(this.title)}</strong>
                        <div class="qe-meta">Đã làm: ${result.answeredCount}/${result.total} câu</div>
                    </div>
                    <div class="qe-score-box">
                        <span class="qe-score">${result.correctCount}/${result.total}</span>
                        <span class="qe-subscore">${showSummary ? `Điểm: ${result.score10}/10 (${result.percent}%)` : 'Chưa nộp bài'}</span>
                    </div>
                </div>
            `;

            const questionsHtml = this.questions.map((q, idx) => {
                const userVal = this.userAnswers[idx] ?? '';
                const isChecked = Boolean(this.checkedMap[idx]);
                const isCorrect = isQuestionCorrect(q, userVal);

                let statusClass = '';
                let feedbackHtml = '';

                if (isChecked) {
                    statusClass = isCorrect ? 'is-correct' : 'is-wrong';
                    const expectedText = q.unit ? `${q.answer} ${q.unit}` : q.answer;
                    feedbackHtml = `
                        <div class="qe-feedback ${isCorrect ? 'ok' : 'err'}">
                            <strong>${isCorrect ? '✓ Chính xác' : '✕ Chưa đúng'}</strong>
                            ${!isCorrect ? ` — Đáp án: <code>${escapeHtml(expectedText)}</code>` : ''}
                            ${q.explain ? `<div class="qe-explain">${escapeHtml(q.explain)}</div>` : ''}
                        </div>
                    `;
                }

                let inputHtml = '';
                if (q.type === 'number' || q.type === 'calc') {
                    inputHtml = `
                        <div class="qe-num-row">
                            <input
                                type="text"
                                inputmode="decimal"
                                class="qe-input"
                                data-q-index="${idx}"
                                value="${escapeHtml(userVal)}"
                                placeholder="Nhập kết quả (VD: 12.5)"
                            >
                            ${q.unit ? `<span class="qe-unit">${escapeHtml(q.unit)}</span>` : ''}
                        </div>
                    `;
                } else {
                    const options = q.options || [];
                    inputHtml = `
                        <div class="qe-options">
                            ${options.map((opt, optIdx) => {
                                const label = typeof opt === 'string' ? opt : opt.label;
                                const value = typeof opt === 'string' ? opt : opt.value;
                                const checkedAttr = normalizeText(userVal) === normalizeText(value) ? 'checked' : '';
                                const inputId = `qe_${this.quizId}_${idx}_${optIdx}`;
                                return `
                                    <label class="qe-option" for="${inputId}">
                                        <input
                                            type="radio"
                                            id="${inputId}"
                                            name="qe_${this.quizId}_${idx}"
                                            data-q-index="${idx}"
                                            value="${escapeHtml(value)}"
                                            ${checkedAttr}
                                        >
                                        <span>${escapeHtml(label)}</span>
                                    </label>
                                `;
                            }).join('')}
                        </div>
                    `;
                }

                return `
                    <article class="qe-card ${statusClass}">
                        <div class="qe-q-head">Câu ${idx + 1}: ${escapeHtml(q.question)}</div>
                        ${inputHtml}
                        <div class="qe-q-actions">
                            <button type="button" class="qe-btn qe-btn-secondary" data-action="check" data-q-index="${idx}">
                                Kiểm tra câu này
                            </button>
                        </div>
                        ${feedbackHtml}
                    </article>
                `;
            }).join('');

            this.container.innerHTML = `
                <div class="qe-wrapper">
                    ${summaryHtml}
                    <div class="qe-list">${questionsHtml}</div>
                    <div class="qe-footer-actions">
                        <button type="button" class="qe-btn qe-btn-primary" data-action="submit">Nộp bài & chấm điểm</button>
                        <button type="button" class="qe-btn qe-btn-ghost" data-action="reset">Làm lại</button>
                    </div>
                </div>
            `;

            this._bindEvents();
        }

        _bindEvents() {
            const root = this.container.querySelector('.qe-wrapper');
            if (!root) return;

            root.querySelectorAll('input[type="radio"]').forEach((radio) => {
                radio.addEventListener('change', (e) => {
                    const idx = Number(e.target.dataset.qIndex);
                    this.setAnswer(idx, e.target.value);
                });
            });

            root.querySelectorAll('input.qe-input').forEach((input) => {
                input.addEventListener('input', (e) => {
                    const idx = Number(e.target.dataset.qIndex);
                    this.setAnswer(idx, e.target.value);
                });
            });

            root.querySelectorAll('button[data-action="check"]').forEach((btn) => {
                btn.addEventListener('click', (e) => {
                    const idx = Number(e.target.dataset.qIndex);
                    this.checkQuestion(idx);
                });
            });

            const submitBtn = root.querySelector('button[data-action="submit"]');
            if (submitBtn) {
                submitBtn.addEventListener('click', () => this.submitAll());
            }

            const resetBtn = root.querySelector('button[data-action="reset"]');
            if (resetBtn) {
                resetBtn.addEventListener('click', () => this.reset());
            }
        }
    }

    global.QuizEngine = QuizEngine;
})(window);
/* Bộ máy làm bài QuizEngine */
.qe-summary {
    background: #fff;
    border-radius: 10px;
    padding: 1rem 1.25rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    box-shadow: 0 2px 8px rgba(0,0,0,0.06);
    margin-bottom: 1.25rem;
    border-left: 5px solid #0056b3;
}

.qe-meta { font-size: 0.88rem; color: #666; }
.qe-score-box { text-align: right; }
.qe-score { font-size: 1.35rem; font-weight: 700; color: #0056b3; display: block; }
.qe-subscore { font-size: 0.85rem; color: #444; }

.qe-list { display: flex; flex-direction: column; gap: 1rem; }

.qe-card {
    background: #fff;
    border-radius: 10px;
    padding: 1.15rem 1.25rem;
    box-shadow: 0 2px 6px rgba(0,0,0,0.05);
    border: 1.5px solid #e5e9f0;
}

.qe-card.is-correct { border-color: #198754; background: #f6fcf9; }
.qe-card.is-wrong { border-color: #dc3545; background: #fff7f8; }

.qe-q-head { font-weight: 600; margin-bottom: 0.75rem; color: #1f2937; }

.qe-options { display: flex; flex-direction: column; gap: 0.5rem; }
.qe-option {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0.55rem 0.75rem;
    border-radius: 8px;
    border: 1px solid #dce3ec;
    cursor: pointer;
    background: #fff;
}
.qe-option:hover { background: #eef5ff; }

.qe-num-row { display: flex; align-items: center; gap: 0.5rem; }
.qe-input {
    width: 190px;
    max-width: 100%;
    padding: 0.55rem 0.75rem;
    border: 1px solid #b9c5d4;
    border-radius: 8px;
    font-size: 1rem;
}
.qe-unit { font-weight: 600; color: #555; }

.qe-q-actions, .qe-footer-actions {
    margin-top: 0.85rem;
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
}

.qe-btn {
    border: none;
    border-radius: 8px;
    padding: 0.6rem 1rem;
    font-size: 0.92rem;
    font-weight: 600;
    cursor: pointer;
}
.qe-btn-primary { background: #0056b3; color: #fff; }
.qe-btn-secondary { background: #e7f1ff; color: #0056b3; }
.qe-btn-ghost { background: #e9ecef; color: #333; }

.qe-feedback {
    margin-top: 0.75rem;
    padding: 0.65rem 0.85rem;
    border-radius: 8px;
    font-size: 0.92rem;
}
.qe-feedback.ok { background: #d1e7dd; color: #0f5132; }
.qe-feedback.err { background: #f8d7da; color: #842029; }
.qe-explain { margin-top: 0.35rem; color: #333; font-size: 0.88rem; }

@media (max-width: 600px) {
    .qe-summary { flex-direction: column; align-items: flex-start; }
    .qe-score-box { text-align: left; }
}
