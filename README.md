import React, { useState } from 'react';
import { Calculator, Trash2 } from 'lucide-react';

const TruthTableCalculator = () => {
  const [expression, setExpression] = useState('');
  const [valueP, setValueP] = useState(false);
  const [valueQ, setValueQ] = useState(false);
  const [valueR, setValueR] = useState(false);
  const [history, setHistory] = useState([]);
  
  const operations = {
    not: { symbol: '¬', name: 'Negación' },
    and: { symbol: '∧', name: 'Conjunción' },
    or: { symbol: '∨', name: 'Disyunción' },
    implies: { symbol: '→', name: 'Condicional' },
    biconditional: { symbol: '↔', name: 'Bicondicional' }
  };
  
  const addToExpression = (value) => {
    setExpression(prev => prev + value);
  };
  
  const clearExpression = () => {
    setExpression('');
  };
  
  const deleteLastChar = () => {
    setExpression(prev => prev.slice(0, -1));
  };
  
  const evaluateExpression = (expr, p, q, r) => {
    try {
      // Reemplazar símbolos por operaciones JavaScript
      let jsExpr = expr
        .replace(/¬/g, '!')
        .replace(/∧/g, '&&')
        .replace(/∨/g, '||')
        .replace(/→/g, '? true : ') // p → q = !p || q = p ? q : true
        .replace(/↔/g, '===')
        .replace(/p/g, p.toString())
        .replace(/q/g, q.toString())
        .replace(/r/g, r.toString());
      
      // Manejar condicional correctamente
      if (expr.includes('→')) {
        // p → q equivale a !p || q
        jsExpr = expr.replace(/p\s*→\s*q/g, `(!${p} || ${q})`);
      }
      
      // Evaluar la expresión
      return Function('"use strict"; return (' + jsExpr + ')')();
    } catch (error) {
      return false;
    }
  };
  
  const calculateResult = () => {
    if (!expression) return false;
    return evaluateExpression(expression, valueP, valueQ, valueR);
  };
  
  const addParentheses = (type) => {
    if (type === 'open') {
      addToExpression('(');
    } else {
      addToExpression(')');
    }
  };
  
  const saveToHistory = () => {
    if (expression) {
      const result = calculateResult();
      const newEntry = {
        expression: expression,
        p: valueP,
        q: valueQ,
        r: valueR,
        result: result,
        timestamp: Date.now()
      };
      setHistory(prev => [newEntry, ...prev.slice(0, 4)]); // Mantener solo 5 entradas
    }
  };
  
  const loadFromHistory = (entry) => {
    setExpression(entry.expression);
    setValueP(entry.p);
    setValueQ(entry.q);
    setValueR(entry.r || false);
  };
  
  const clearHistory = () => {
    setHistory([]);
  };
  
  const result = calculateResult();
  
  return (
    <div className="max-w-md mx-auto mt-8 p-6 bg-gray-900 rounded-2xl shadow-2xl">
      {/* Display */}
      <div className="bg-black p-4 rounded-lg mb-6">
        <div className="text-green-400 text-right text-sm mb-1 min-h-6">
          {expression || 'Construir expresión...'}
        </div>
        <div className="text-green-400 text-right text-sm mb-1">
          p = {valueP ? '1' : '0'}, q = {valueQ ? '1' : '0'}, r = {valueR ? '1' : '0'}
        </div>
        <div className="text-green-400 text-right text-3xl font-bold">
          {result ? '1' : '0'}
        </div>
      </div>
      
      {/* Logo */}
      <div className="flex items-center justify-center mb-6">
        <Calculator className="w-6 h-6 text-gray-400 mr-2" />
        <span className="text-gray-300 font-bold">LOGIC CALC PRO</span>
      </div>
      
      {/* Variables */}
      <div className="grid grid-cols-3 gap-2 mb-4">
        <button
          onClick={() => setValueP(!valueP)}
          className={`p-3 rounded-lg text-center font-bold transition-all ${
            valueP 
              ? 'bg-blue-500 text-white shadow-lg transform scale-105' 
              : 'bg-gray-700 text-gray-400 hover:bg-gray-600'
          }`}
        >
          <div className="text-xs opacity-80">Variable</div>
          <div className="text-lg">p = {valueP ? '1' : '0'}</div>
        </button>
        
        <button
          onClick={() => setValueQ(!valueQ)}
          className={`p-3 rounded-lg text-center font-bold transition-all ${
            valueQ 
              ? 'bg-blue-500 text-white shadow-lg transform scale-105' 
              : 'bg-gray-700 text-gray-400 hover:bg-gray-600'
          }`}
        >
          <div className="text-xs opacity-80">Variable</div>
          <div className="text-lg">q = {valueQ ? '1' : '0'}</div>
        </button>
        
        <button
          onClick={() => setValueR(!valueR)}
          className={`p-3 rounded-lg text-center font-bold transition-all ${
            valueR 
              ? 'bg-blue-500 text-white shadow-lg transform scale-105' 
              : 'bg-gray-700 text-gray-400 hover:bg-gray-600'
          }`}
        >
          <div className="text-xs opacity-80">Variable</div>
          <div className="text-lg">r = {valueR ? '1' : '0'}</div>
        </button>
      </div>
      
      {/* Variable Input Buttons */}
      <div className="grid grid-cols-3 gap-2 mb-4">
        <button
          onClick={() => addToExpression('p')}
          className="p-2 bg-purple-600 hover:bg-purple-700 text-white rounded-lg font-bold transition-all text-sm"
        >
          Agregar p
        </button>
        <button
          onClick={() => addToExpression('q')}
          className="p-2 bg-purple-600 hover:bg-purple-700 text-white rounded-lg font-bold transition-all text-sm"
        >
          Agregar q
        </button>
        <button
          onClick={() => addToExpression('r')}
          className="p-2 bg-purple-600 hover:bg-purple-700 text-white rounded-lg font-bold transition-all text-sm"
        >
          Agregar r
        </button>
      </div>
      
      {/* Logic Operations */}
      <div className="grid grid-cols-2 gap-3 mb-4">
        <button
          onClick={() => addToExpression('¬')}
          className="p-3 bg-orange-600 hover:bg-orange-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">¬</div>
          <div className="text-xs">Negación</div>
        </button>
        
        <button
          onClick={() => addToExpression('∧')}
          className="p-3 bg-orange-600 hover:bg-orange-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">∧</div>
          <div className="text-xs">Conjunción</div>
        </button>
        
        <button
          onClick={() => addToExpression('∨')}
          className="p-3 bg-orange-600 hover:bg-orange-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">∨</div>
          <div className="text-xs">Disyunción</div>
        </button>
        
        <button
          onClick={() => addToExpression('→')}
          className="p-3 bg-orange-600 hover:bg-orange-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">→</div>
          <div className="text-xs">Condicional</div>
        </button>
      </div>
      
      {/* More Operations */}
      <div className="grid grid-cols-2 gap-3 mb-4">
        <button
          onClick={() => addToExpression('↔')}
          className="p-3 bg-orange-600 hover:bg-orange-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">↔</div>
          <div className="text-xs">Bicondicional</div>
        </button>
        
        <button
          onClick={() => addParentheses('open')}
          className="p-3 bg-yellow-600 hover:bg-yellow-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">(</div>
          <div className="text-xs">Paréntesis</div>
        </button>
      </div>
      
      {/* Parentheses and Control */}
      <div className="grid grid-cols-3 gap-3 mb-4">
        <button
          onClick={() => addParentheses('close')}
          className="p-3 bg-yellow-600 hover:bg-yellow-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">)</div>
          <div className="text-xs">Cerrar</div>
        </button>
        
        <button
          onClick={deleteLastChar}
          className="p-3 bg-red-600 hover:bg-red-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">⌫</div>
          <div className="text-xs">Borrar</div>
        </button>
        
        <button
          onClick={clearExpression}
          className="p-3 bg-red-600 hover:bg-red-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">C</div>
          <div className="text-xs">Limpiar</div>
        </button>
      </div>
      
      {/* Calculate and Save */}
      <div className="grid grid-cols-2 gap-3 mb-4">
        <button
          onClick={saveToHistory}
          className="p-3 bg-green-600 hover:bg-green-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">=</div>
          <div className="text-xs">Calcular</div>
        </button>
        
        <button
          onClick={() => {
            setValueP(false);
            setValueQ(false);
            setValueR(false);
            setExpression('');
          }}
          className="p-3 bg-gray-600 hover:bg-gray-700 text-white rounded-lg font-bold transition-all"
        >
          <div className="text-lg">AC</div>
          <div className="text-xs">Todo</div>
        </button>
      </div>
      
      {/* History */}
      {history.length > 0 && (
        <div className="bg-gray-800 rounded-lg p-4 mb-4">
          <div className="flex items-center justify-between mb-3">
            <h3 className="text-gray-300 text-sm font-bold">HISTORIAL</h3>
            <button
              onClick={clearHistory}
              className="text-red-400 hover:text-red-300"
            >
              <Trash2 className="w-4 h-4" />
            </button>
          </div>
          <div className="space-y-2 max-h-32 overflow-y-auto">
            {history.map((entry, index) => (
              <button
                key={entry.timestamp}
                onClick={() => loadFromHistory(entry)}
                className="w-full text-left p-2 bg-gray-700 hover:bg-gray-600 rounded text-xs transition-all"
              >
                <div className="text-yellow-400">{entry.expression}</div>
                <div className="text-gray-300">
                  p={entry.p ? '1' : '0'}, q={entry.q ? '1' : '0'}, r={entry.r ? '1' : '0'} → {entry.result ? '1' : '0'}
                </div>
              </button>
            ))}
          </div>
        </div>
      )}
      
      {/* Truth Table for Current Expression */}
      {expression && (
        <div className="bg-gray-800 rounded-lg p-4">
          <h3 className="text-gray-300 text-sm font-bold mb-3 text-center">
            TABLA DE VERDAD: {expression}
          </h3>
          <div className="overflow-x-auto">
            <table className="w-full text-xs">
              <thead>
                <tr className="bg-gray-700">
                  <th className="p-1 text-gray-300">p</th>
                  <th className="p-1 text-gray-300">q</th>
                  <th className="p-1 text-gray-300">r</th>
                  <th className="p-1 text-yellow-400 font-bold">({expression})</th>
                </tr>
              </thead>
              <tbody>
                {[
                  [false, false, false],
                  [false, false, true],
                  [false, true, false],
                  [false, true, true],
                  [true, false, false],
                  [true, false, true],
                  [true, true, false],
                  [true, true, true]
                ].map(([p, q, r], index) => (
                  <tr key={index} className={index % 2 === 0 ? 'bg-gray-900' : 'bg-gray-800'}>
                    <td className="p-1 text-center text-gray-300">{p ? 'V' : 'F'}</td>
                    <td className="p-1 text-center text-gray-300">{q ? 'V' : 'F'}</td>
                    <td className="p-1 text-center text-gray-300">{r ? 'V' : 'F'}</td>
                    <td className="p-1 text-center text-yellow-400 font-bold">
                      {evaluateExpression(expression, p, q, r) ? 'V' : 'F'}
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
          
          {/* Legend */}
          <div className="mt-3 text-xs text-gray-400 text-center">
            <div className="grid grid-cols-2 gap-2">
              <div>V = Verdadero, F = Falso</div>
              <div>La última columna muestra tu expresión</div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
};

export default TruthTableCalculator;
