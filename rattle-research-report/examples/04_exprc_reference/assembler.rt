// Copyright 2026 Anthropic PBC
// SPDX-License-Identifier: Apache-2.0

//! The instructions that the compiler uses, and their bytes. Contracts see each as the model's own.

use core::marker::Model;

ghost { use Rattle.exprc.specs.Assembler as model };
ghost { from Rattle.exprc.specs.Process use as_bytes };

#[derive(Clone, Copy)]
pub enum Reg {
    Rax,
    Rcx,
    Rdx,
    Rbx,
    Rsp,
    Rsi = 6,
    Rdi,
}

#[derive(Clone, Copy)]
pub enum AluOp {
    Add,
    Sub,
    And,
    Or,
    Xor,
}

#[derive(Clone, Copy)]
pub enum Cond {
    NotEqual,
    NonNegative,
}

/// The destination comes first.
#[derive(Clone, Copy)]
pub enum Instr {
    Mov(Reg, Reg),
    MovImm(Reg, u64),
    Neg(Reg),
    Not(Reg),
    Alu(AluOp, Reg, Reg),
    Imul(Reg, Reg),
    Div(Reg),
    Test(Reg),
    Push(Reg),
    Pop(Reg),
    /// The offset counts from the end of the jump.
    JumpIf(Cond, i8),
    Syscall,
}

impl Model for Reg {
    ghost Value = { model.Gpr };
    ghost Rax = { model.Gpr.rax };
    ghost Rcx = { model.Gpr.rcx };
    ghost Rdx = { model.Gpr.rdx };
    ghost Rbx = { model.Gpr.rbx };
    ghost Rsp = { model.Gpr.rsp };
    ghost Rsi = { model.Gpr.rsi };
    ghost Rdi = { model.Gpr.rdi };
}

impl Model for AluOp {
    ghost Value = { model.AluOp };
    ghost Add = { model.AluOp.add };
    ghost Sub = { model.AluOp.sub };
    ghost And = { model.AluOp.and };
    ghost Or = { model.AluOp.or };
    ghost Xor = { model.AluOp.xor };
}

impl Model for Cond {
    ghost Value = { model.Cond };
    ghost NotEqual = { model.Cond.notEqual };
    ghost NonNegative = { model.Cond.nonNegative };
}

impl Model for Instr {
    ghost Value = { model.Instr };
    ghost Mov = { model.mov };
    ghost MovImm = { model.mov_imm };
    ghost Neg = { model.neg };
    ghost Not = { model.not };
    ghost Alu = { model.alu };
    ghost Imul = { model.imul };
    ghost Div = { model.div };
    ghost Test = { model.test };
    ghost Push = { model.push };
    ghost Pop = { model.pop };
    ghost JumpIf = { model.jump_if };
    ghost Syscall = { model.syscall };
}

/// The prefix for 64-bit operands.
const REX_W: u8 = 0x48;

pub const JUMP_SIZE: i8 = 2;

pub fn assemble(mut instrs: &[Instr]) -> Vec<u8>
    ensures { model.EncodesAll result instrs.now }
{
    let mut code = Vec::new();
    while let [first, rest @ ..] = instrs {
        encode(&mut code, *first);
        instrs = rest;
    }
    code
}

pub fn encode(code: &mut Vec<u8>, instr: Instr)
    ensures { (bytes : List ℕ) × (code.new ≡ code.old ++ bytes) × model.Encodes bytes instr }
{
    match instr {
        Instr::Mov(dst, src) => code.extend_from_slice(&[
            REX_W,
            0x89,
            mod_rm(number(src), number(dst)),
        ]),
        Instr::MovImm(dst, bits) => encode_mov_imm(code, dst, bits),
        Instr::Neg(r) => code.extend_from_slice(&[REX_W, 0xF7, mod_rm(3, number(r))]),
        Instr::Not(r) => code.extend_from_slice(&[REX_W, 0xF7, mod_rm(2, number(r))]),
        Instr::Alu(op, dst, src) => encode_alu(code, op, dst, src),
        Instr::Imul(dst, src) => code.extend_from_slice(&[
            REX_W,
            0x0F,
            0xAF,
            mod_rm(number(dst), number(src)),
        ]),
        Instr::Div(r) => code.extend_from_slice(&[REX_W, 0xF7, mod_rm(6, number(r))]),
        Instr::Test(r) => code.extend_from_slice(&[REX_W, 0x85, mod_rm(number(r), number(r))]),
        Instr::Push(r) => code.push(0x50 + number(r)),
        Instr::Pop(r) => code.push(0x58 + number(r)),
        Instr::JumpIf(cond, offset) => encode_jump(code, cond, offset),
        Instr::Syscall => code.extend_from_slice(&[0x0F, 0x05]),
    }
}

/// Uses the four-byte form if the number fits in an `i32`.
fn encode_mov_imm(code: &mut Vec<u8>, dst: Reg, bits: u64)
    ensures {
        (bytes : List ℕ) × (code.new ≡ code.old ++ bytes)
        × model.Encodes bytes (model.mov_imm dst bits)
    }
{
    if bits < 0x8000_0000 || 0xFFFF_FFFF_8000_0000 <= bits {
        code.extend_from_slice(&[REX_W, 0xC7, mod_rm(0, number(dst))]);
        little_endian(code, 4, bits);
    } else {
        code.extend_from_slice(&[REX_W, 0xB8 + number(dst)]);
        little_endian(code, 8, bits);
    }
}

fn encode_alu(code: &mut Vec<u8>, op: AluOp, dst: Reg, src: Reg)
    ensures {
        (bytes : List ℕ) × (code.new ≡ code.old ++ bytes)
        × model.Encodes bytes (model.alu op dst src)
    }
{
    let opcode = match op {
        AluOp::Add => 0x01,
        AluOp::Sub => 0x29,
        AluOp::And => 0x21,
        AluOp::Or => 0x09,
        AluOp::Xor => 0x31,
    };
    code.extend_from_slice(&[REX_W, opcode, mod_rm(number(src), number(dst))]);
}

fn encode_jump(code: &mut Vec<u8>, cond: Cond, offset: i8)
    ensures {
        (bytes : List ℕ) × (code.new ≡ code.old ++ bytes)
        × model.Encodes bytes (model.jump_if cond offset)
    }
{
    match cond {
        Cond::NotEqual => code.push(0x75),
        Cond::NonNegative => code.push(0x79),
    }
    little_endian(code, 1, (offset as i64).cast_unsigned());
}

/// The byte that names a register, and either another register or more of the opcode.
fn mod_rm(reg: u8, rm: u8) -> u8
    requires { (reg < 8) × (rm < 8) }
    ensures { result ≡ 0xC0 + 8 * reg + rm }
{
    0xC0 + 8 * reg + rm
}

fn number(r: Reg) -> u8
    ensures { (result ≡ model.Gpr-number r) × (result < 8) }
{
    r as u8
}

pub fn little_endian(out: &mut Vec<u8>, mut width: u8, mut value: u64)
    ensures {
        (bytes : List ℕ) × (out.new ≡ out.old ++ bytes)
        × (as_bytes bytes ≡ model.bytes_of width value)
    }
{
    while width > 0 {
        out.push((value % 256) as u8);
        value /= 256;
        width -= 1;
    }
}
