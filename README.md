# \# LCR Document Digitization System

# 

# A web system that digitizes scanned Philippine Local Civil Registry forms. It reads the text, extracts the fields, and lets staff review and correct them before saving. Undergraduate thesis, Tarlac State University, College of Computer Studies.

# 

# \## Folders

# 

# | Folder | What it is |

# |---|---|

# | `frontend/` | The website (Next.js, TypeScript) |

# | `backend/` | The OCR and extraction API (Python, Flask) |

# 

# \## How it works

# 

# 1\. Scan the registry form

# 2\. Recognize the text (CRNN-CTC)

# 3\. Extract the fields (NER and form classification)

# 4\. Staff review, correct, and save to the database (Supabase)

# 

# \## Supported forms

# 

# | Form | Document |

# |---|---|

# | 1A (from Form 102) | Birth certificate |

# | 2A (from Form 103) | Death certificate |

# | 3A (from Form 97) | Marriage certificate |

# | 54 (from Form 90) | Marriage license |

# 

# \## Run it locally

# 

# Model files are stored with Git LFS, so run `git lfs install` before cloning.

# 

# \*\*Frontend\*\*

# 

# &#x20;   cd frontend

# &#x20;   npm install

# &#x20;   npm run dev

# 

# Copy `.env.example` to `.env.local` and fill in:

# \- `NEXT\_PUBLIC\_SUPABASE\_URL`

# \- `NEXT\_PUBLIC\_SUPABASE\_ANON\_KEY`

# 

# \*\*Backend\*\*

# 

# &#x20;   cd backend

# &#x20;   pip install -r requirements.txt

# &#x20;   python app.py

# 

# The API runs on port 7860. A Dockerfile is included. On Windows, set `POPPLER\_PATH` in a `.env` file so PDFs can be read.

# 

# \## Deployment

# 

# \- Frontend: Vercel

# \- Backend: Hugging Face Space (Docker)

# \- Database: Supabase

