# Desafio_DIO_Criacao_API
O resultado será um projeto que:

Usa query parameters para filtrar atletas (nome e cpf)

Customiza o retorno de dados

Trata exceção de integridade (IntegrityError)

Implementa paginação com fastapi-pagination

Estrutura do Projeto
app/
│── main.py
│── database.py
│── models.py
│── schemas.py
│── crud.py
│── routers/
│     └── atleta.py
│── Dockerfile
│── requirements.txt

1️⃣ Banco e Models (models.py)
from sqlalchemy import Column, Integer, String
from app.database import Base

class Atleta(Base):
    __tablename__ = "atletas"

    id = Column(Integer, primary_key=True, index=True)
    nome = Column(String, index=True)
    cpf = Column(String, unique=True, index=True)
    centro_treinamento = Column(String)
    categoria = Column(String)

2️⃣ Schemas (schemas.py)
from pydantic import BaseModel

class AtletaBase(BaseModel):
    nome: str
    cpf: str
    centro_treinamento: str
    categoria: str

class AtletaCreate(AtletaBase):
    pass

class AtletaOut(BaseModel):
    nome: str
    centro_treinamento: str
    categoria: str

    class Config:
        orm_mode = True

3️⃣ Conexão com o banco (database.py)
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

SQLALCHEMY_DATABASE_URL = "sqlite:///./db.sqlite3"

engine = create_engine(SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

4️⃣ CRUD com tratamento de exceção (crud.py)
from sqlalchemy.orm import Session
from sqlalchemy.exc import IntegrityError
from fastapi import HTTPException, status
from app import models, schemas

def criar_atleta(db: Session, atleta: schemas.AtletaCreate):
    novo_atleta = models.Atleta(**atleta.dict())
    db.add(novo_atleta)
    try:
        db.commit()
        db.refresh(novo_atleta)
        return novo_atleta
    except IntegrityError:
        db.rollback()
        raise HTTPException(
            status_code=status.HTTP_303_SEE_OTHER,
            detail=f"Já existe um atleta cadastrado com o cpf: {atleta.cpf}"
        )

def listar_atletas(db: Session, nome: str = None, cpf: str = None, limit: int = 10, offset: int = 0):
    query = db.query(models.Atleta)
    if nome:
        query = query.filter(models.Atleta.nome.ilike(f"%{nome}%"))
    if cpf:
        query = query.filter(models.Atleta.cpf == cpf)
    return query.limit(limit).offset(offset).all()

5️⃣ Rotas com Query Parameters e Custom Response (routers/atleta.py)
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from typing import List
from app import crud, schemas, database
from fastapi_pagination import Page, paginate

router = APIRouter(prefix="/atletas", tags=["Atletas"])

@router.post("/", response_model=schemas.AtletaOut)
def criar(atleta: schemas.AtletaCreate, db: Session = Depends(database.get_db)):
    return crud.criar_atleta(db, atleta)

@router.get("/", response_model=Page[schemas.AtletaOut])
def listar(nome: str = None, cpf: str = None, limit: int = 10, offset: int = 0, db: Session = Depends(database.get_db)):
    atletas = crud.listar_atletas(db, nome, cpf, limit, offset)
    return paginate(atletas)

6️⃣ Arquivo principal (main.py)
from fastapi import FastAPI
from app.database import Base, engine
from app.routers import atleta
from fastapi_pagination import add_pagination

Base.metadata.create_all(bind=engine)

app = FastAPI(title="API de Atletas com FastAPI e Docker")

app.include_router(atleta.router)

add_pagination(app)

7️⃣ Dependências (requirements.txt)
fastapi
uvicorn
sqlalchemy
pydantic
fastapi-pagination

8️⃣ Dockerfile
FROM python:3.11

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]

9️⃣ Execução com Docker
docker build -t api-atletas .
docker run -p 8000:8000 api-atletas
